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
