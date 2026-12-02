## `v1.30.1` --> `v1.31.0`

### Opensearch3

Update the configuration on the opensearch cluster: `reindex.remote.allowlist: ["10.247.6.41:9200", "10.247.6.42:9200", "10.247.6.43:9200"]`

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