## `v1.30.1` --> `v1.31.0`

### Opensearch3

Update the configuration on the opensearch cluster: `reindex.remote.allowlist: []`

Update the config: `INVENIO_SEARCH_HOSTS`.
#### Cluster configuration

```python
from invenio_app.factory import create_api
from invenio_search import current_search_client
with create_api().app_context():
    current_search_client.cluster.put_settings(
        body={"persistent": {"indices.query.bool.max_clause_count": 65536}})
    print(current_search_client.cluster.get_settings(flat_settings=True)["persistent"])
```

#### Clear organisation cache
```python
from rero_ils.theme.views import current_cache

current_cache.delete('organisation_by_viewcode:nj')
current_cache.delete('organisation_by_viewcode:bulle')
current_cache.delete('organisation_by_viewcode:rbnj')
```
#### Create indexes

```bash
invenio reroils index init --force
invenio reroils migrations index init
invenio reroils index queue init
invenio index delete loans-loan-v1.0.0 --force --yes-i-know
```

#### Remote reindex [5h]

Duration: operation_logs-2026(0:34:48), documents(0:17:08), hodings(0:05:12), items(0:08:39), loans(0:16:03) 
```python
import time

from invenio_search import current_search
from invenio_search import current_search_client as new
from opensearchpy import OpenSearch

from rero_ils.modules.migrations.api import Migration

# Old Elasticsearch 7 cluster: listed in reindex.remote.allowlist of the new one.
OLD_HOSTS = ["10.247.6.41:9200", "10.247.6.42:9200", "10.247.6.43:9200"]
REMOTE = {
    "host": "http://10.247.6.41:9200",
    "socket_timeout": "5m",
    "connect_timeout": "30s",
}
old = OpenSearch(hosts=OLD_HOSTS, timeout=60)


def duration(seconds):
    """Format a duration as h:mm:ss."""
    minutes, seconds = divmod(int(seconds), 60)
    return f"{minutes // 60}:{minutes % 60:02}:{seconds:02}"


def reindex(source, dest, size=1000):
    """Copy `source` (index or alias of the old cluster) into `dest` (new cluster)."""
    if not old.indices.exists(index=source):
        print(f"{source}: absent from the old cluster, skipped")
        return
    if not new.indices.exists(index=dest):
        print(f"{dest}: absent from the new cluster, skipped")
        return
    start = time.monotonic()
    # No replica and no refresh during the copy, restored afterwards.
    settings = next(iter(new.indices.get_settings(index=dest, flat_settings=True).values()))["settings"]
    replicas = settings.get("index.number_of_replicas", "1")
    refresh = settings.get("index.refresh_interval")  # None: the default
    new.indices.put_settings(index=dest, body={"index": {"number_of_replicas": 0, "refresh_interval": "-1"}})

    task = new.reindex(
        body={
            "source": {"remote": REMOTE, "index": source, "size": size},
            "dest": {"index": dest, "version_type": "external"},
        },
        wait_for_completion=False,
    )["task"]
    while not (status := new.tasks.get(task_id=task))["completed"]:
        s = status["task"]["status"]
        print(
            f"\r{source}: {s['created'] + s['updated']}/{s['total']} ({duration(time.monotonic() - start)})",
            end="",
            flush=True,
        )
        time.sleep(10)

    new.indices.put_settings(index=dest, body={"index": {"number_of_replicas": replicas, "refresh_interval": refresh}})
    new.indices.refresh(index=dest)
    errors = status.get("error") or status.get("response", {}).get("failures")
    expected = old.count(index=source)["count"]
    copied = new.count(index=dest)["count"]
    flag = "OK" if copied == expected and not errors else "CHECK"
    print(f"\r{flag} {source} -> {dest}: {copied}/{expected} in {duration(time.monotonic() - start)}")
    if errors:
        print("   ", str(errors)[:1000])


total_start = time.monotonic()

# 1. The records: one index per mapping, same alias on both clusters.
for alias in sorted(current_search.mappings):
    reindex(alias, alias)

# 2. The operation logs, only in the search engine: one index per year,
#    created from the operation_logs template. 2025 first, then the other
#    years in order.
FIRST_OPERATION_LOGS = "operation_logs-2026"
operation_logs = sorted(i["index"] for i in old.cat.indices(index="operation_logs-*", format="json"))
for name in sorted(operation_logs, key=lambda name: name != FIRST_OPERATION_LOGS):
    if not new.indices.exists(index=name):
        new.indices.create(index=name)
    reindex(name, name)

# 3. The migrations, only in the search engine: the index of the migrations,
#    then the data index of each migration.
reindex("migrations", "migrations")
for migration in Migration.search().params(size=500).scan():
    if not new.indices.exists(index=migration.data_index_name):
        migration.data_class.init()
    reindex(migration.data_index_name, migration.data_index_name)

print(f"Total: {duration(time.monotonic() - total_start)}")
```
#### Clean

- remove the old es cluster
- remove the reindex.remote.allowlist from the opensearch configuration
- adapt zabbix

### Anonymise notification logs (https://github.com/rero/rero-ils/pull/4315)

```python
"""Anonymize the notification logs of already anonymized loans.

To run once in the application context, e.g.: invenio shell < anonymize_notification_logs.py
"""

from itertools import batched

from invenio_search import current_search_client
from invenio_search.engine import dsl

from rero_ils.modules.loans.api import LoansSearch
from rero_ils.modules.operation_logs.api import OperationLog, OperationLogsSearch

ANONYMIZE_SCRIPT = """
ctx._source.loan.patron.name = 'anonymized';
ctx._source.loan.patron.pid = 'anonymized';
ctx._source.notification.recipients = ['anonymized'];
"""

query = (
    OperationLogsSearch()
    .filter("term", record__type="notif")
    .exclude("term", loan__patron__pid="anonymized")
    .source("loan.pid")
)
loan_pids = {hit.loan.pid for hit in query.scan()}
print(f"Loans with non-anonymized notification logs: {len(loan_pids)}")
updated = 0
for chunk in batched(loan_pids, 1000):
    query = LoansSearch().filter("terms", pid=list(chunk)).filter("term", to_anonymize=True).source("pid")
    if anonymized_pids := [hit.pid for hit in query.scan()]:
        response = (
            dsl.UpdateByQuery(using=current_search_client, index=OperationLog.index_name)
            .filter("term", record__type="notif")
            .filter("terms", loan__pid=anonymized_pids)
            .script(source=ANONYMIZE_SCRIPT)
            .params(request_timeout=300)
            .execute()
        )
        updated += response.updated
OperationLogsSearch.flush_and_refresh()
print(f"Anonymized notification logs: {updated}")
```

### Active the es snapshots

## `v1.29.0` --> `v1.30.0`

## Before deployment

### Environment

- Change the variable for cache : "INVENIO_CACHE_TYPE=redis" -> "INVENIO_CACHE_TYPE=RedisCache"

### Check the issues against their holdings (blocking)

Issues must now have the same location and circulation category as their serial holdings. This is checked on every commit, including during circulation. An issue that does not match can no longer be checked out or checked in.

Run in `invenio shell` (read-only):

```python
from sqlalchemy import func, or_
from sqlalchemy.orm import aliased

from invenio_db import db
from rero_ils.modules.holdings.models import HoldingMetadata
from rero_ils.modules.items.models import ItemMetadata


def pid(column, *path):
    """Extract the pid of a `$ref` stored under `path`."""
    return func.regexp_replace(column[(*path, "$ref")].as_string(), ".*/", "")


item, holding = ItemMetadata, aliased(HoldingMetadata)
query = (
    db.session.query(
        item.json["pid"].as_string(),
        holding.json["pid"].as_string(),
        pid(item.json, "location"),
        pid(holding.json, "location"),
        pid(item.json, "item_type"),
        pid(holding.json, "circulation_category"),
    )
    .join(holding, holding.json["pid"].as_string() == pid(item.json, "holding"))
    .filter(
        item.json["type"].as_string() == "issue",
        holding.json["holdings_type"].as_string() == "serial",
        or_(
            pid(item.json, "location") != pid(holding.json, "location"),
            pid(item.json, "item_type") != pid(holding.json, "circulation_category"),
        ),
    )
)
rows = query.all()
for item_pid, hold_pid, item_loc, hold_loc, item_type, hold_type in rows:
    print(f"item {item_pid} / holding {hold_pid}: location {item_loc} vs {hold_loc}, item_type {item_type} vs {hold_type}")
print(f"{len(rows)} divergent issues")
```

Fix every issue it reports before deploying, for example by saving the item from the professional interface.


## Deployment

### Database

```bash
uv run invenio alembic upgrade
```

### Search index

```bash
# ES templates: operation_logs goes from 8 to 2 shards; migrations goes to 1 shard / 1 replica
echo 'from invenio_search.proxies import current_search; print(list(current_search.put_templates()))' | uv run invenio shell

# new fields: items.harvested, patron_transactions.transaction_library
uv run invenio reroils index update_mapping
```
```python
# the library of a fee is now the item's owning library
from rero_ils.modules.patron_transactions.api import PatronTransactionsSearch, PatronTransaction
s = PatronTransactionsSearch()
pids = [hit.pid for hit in s.filter('term', status='open').source('pid').scan()]
errors = []
total = len(pids)
for idx, pid in enumerate(pids, 1):
    pttr = PatronTransaction.get_record_by_pid(pid)
    try:
        pttr.reindex()
        print(f'{idx}/{total}', end='\r')
    except Exception as err:
        #raise(err)
        print(f'error: {pid}', err)
        errors.append(pid)
```

## After deployment (Memovs)

### Harvester configuration

Use the production PIDs for the location and the item type:

```bash
# verify "Archives audiovisuelles" location pid
uv run invenio reroils api-harvester add-source VS-MEMO --url https://archives.memovs.ch/docs/api/ --classname rero_ils.modules.api_harvester.memovs.api.ApiMemovs --code memovs --update --setting location_pid=1223 --setting item_type_pid=67
uv run invenio reroils api-harvester info

uv run invenio reroils api-harvester harvest -n VS-MEMO -v -f 1990-01-01 2>&1 |tee /network/nfs/data_ils/ils/test/logs/memovs.log
```

### 6. Scheduled tasks

The tasks are created disabled. Enable them once the harvesting should start:

```bash
uv run invenio reroils scheduler enable-tasks -n celery.harvest-vs-memo -n celery.delete-vs-memo -v
```

### API Harvester


### Delete old MEMOVS
```bash
# dry run, keeping the PIDs listed in the xlsx keep-list
uv run --with openpyxl /network/nfs/data_ils/ils/scripts/memovs/delete_memovs_records.py \
    reroils utils delete-memovs --mode old \
    --keep-file /network/nfs/data_ils/ils/scripts/memovs/Notice_Rero_a_garder.xlsx

# commit, backing up every deleted record and logging results to xlsx
uv run --with openpyxl /network/nfs/data_ils/ils/scripts/memovs/delete_memovs_records.py \
    reroils utils delete-memovs --mode old \
    --keep-file /network/nfs/data_ils/ils/scripts/memovs/Notice_Rero_a_garder.xlsx \
    --save /network/nfs/data_ils/ils/scripts/memovs/memovs_backup.json \
    --log /network/nfs/data_ils/ils/scripts/memovs/memovs_delete.xlsx -c
```

### Flask wiki

- Reindex the wiki search: `uv run invenio flask_wiki init-index && uv run invenio flask_wiki index`
