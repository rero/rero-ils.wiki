# Migration workflow steps

## `v17.x` --> `v18.0` (In progress)

### Update Mappings

`poetry run invenio rero es index update-mapping`

### Alembic

- `poetry run invenio alembic upgrade e63e5dfa2416`

in case of errors
```python

from logging import getLogger

# revision identifiers, used by Alembic.
from rero_ils.modules.vendors.api import Vendor, VendorsIndexer, VendorsSearch
from rero_ils.modules.vendors.models import VendorContactType

revision = 'e63e5dfa2416'
down_revision = 'e3eb396b39bb'
branch_labels = ()
depends_on = None

LOGGER = getLogger('alembic')
indexing_chunck_size = 1000

def _indexing_records(record_ids):
    """Indexing some record based on record uuid."""
    if not record_ids:
        return

    LOGGER.info(f'Indexing {len(record_ids)} records ....')
    indexer = VendorsIndexer()
    chunks = [
        record_ids[x:x + indexing_chunck_size]
        for x in range(0, len(record_ids), indexing_chunck_size)
    ]
    total_indexed = 0
    for chuncked_ids in chunks:
        indexer.bulk_index(chuncked_ids)
        _, count = indexer.process_bulk_queue()
        total_indexed += count[0]
        LOGGER.info(f'{total_indexed}/{len(record_ids)} records indexed.')

uuids = [hit.meta.id for hit in VendorsSearch().source(False).scan()]
uuids_to_reindex = []
for uuid in uuids:
    record = Vendor.get_record(uuid)
    changes = False
    if contact_info := record.pop('default_contact', None):
        contact_info['type'] = VendorContactType.DEFAULT
        record.setdefault('contacts', []).append(contact_info)
        changes = True
    if contact_info := record.pop('order_contact', None):
        contact_info['type'] = VendorContactType.ORDER
        if record.get('contacts', [{}])[0].get('city'):
            contact_info.setdefault('city', record['contacts'][0]['city'])
        record.setdefault('contacts', []).append(contact_info)
        changes = True
    if changes:
        LOGGER.info(f'* Updating vendor#{record.pid} [{uuid}]...')
        try:
            record.update(record, dbcommit=True, reindex=False)
            uuids_to_reindex.append(uuid)
        except Exception as e:
            LOGGER.error(f'Error for pid {record.pid}')
_indexing_records(uuids_to_reindex)
```
- `poetry run invenio alembic upgrade 64a5cc96f96e`

in case of errors

```python
# -*- coding: utf-8 -*-
#
# RERO ILS
# Copyright (C) 2019-2023 RERO
# Copyright (C) 2019-2023 UCLouvain
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU Affero General Public License as published by
# the Free Software Foundation, version 3 of the License.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
# GNU Affero General Public License for more details.
#
# You should have received a copy of the GNU Affero General Public License
# along with this program. If not, see <http://www.gnu.org/licenses/>.

"""Update claimed issue status."""

from logging import getLogger

from invenio_db import db

from rero_ils.modules.items.api import Item, ItemsIndexer, ItemsSearch
from rero_ils.modules.items.models import ItemIssueStatus

# revision identifiers, used by Alembic.
revision = '64a5cc96f96e'
down_revision = '8d97be2c8ad6'
branch_labels = ()
depends_on = None

LOGGER = getLogger('alembic')
chunck_size = 1000


def upgrade():
    """Update item issue obsolete 'claimed' status."""
    query = ItemsSearch() \
        .filter('term', issue__status='claimed') \
        .source(False)
    uuids = [hit.meta.id for hit in query.scan()]
    for idx, uuid in enumerate(uuids, 1):
        record = Item.get_record(uuid)
        LOGGER.info(f'[{idx}/{len(uuids)}] Processing Item#{record.pid} '
                    f'[{record.id}]...')
        status = ItemIssueStatus.LATE
        if record['issue'].get('received_date'):
            status = ItemIssueStatus.RECEIVED
        record['issue']['status'] = status
        record.get('issue', {}).pop('claims_count', None)
        record.update(record, commit=True)
        if idx % chunck_size == 0:  # commit DB changes every 1000 changes.
            db.session.commit()
    db.session.commit()
    _indexing_records(uuids)


def downgrade():
    """Downgrade item data model."""
    # Cannot reverse the upgrade process because we cannot determine the
    # candidates for downgrade as some issues has already states RECEIVED or
    # LATE.


def _indexing_records(record_ids):
    """Indexing some record based on record uuid."""
    if not record_ids:
        return

    LOGGER.info(f'Indexing {len(record_ids)} records ....')
    indexer = ItemsIndexer()
    chunks = [
        record_ids[x:x + chunck_size]
        for x in range(0, len(record_ids), chunck_size)
    ]
    total_indexed = 0
    for chuncked_ids in chunks:
        indexer.bulk_index(chuncked_ids)
        _, count = indexer.process_bulk_queue()
        total_indexed += count[0]
        LOGGER.info(f'{total_indexed}/{len(record_ids)} records indexed.')

upgrade()
```

- `poetry run invenio alembic upgrade 64a5cc96f96e` (2x)

### Process stats
Re-process statistics for number_of_validated_requests for the month of June so that the numbers are correct

### Libraries

- reindexing in a new library index
- copy configuration for serial acquisition settings from acquisition settings.

```python
from rero_ils.modules.libraries.api import Library, LibrariesSearch

print('Updating libraries acquisition settings...')
libraries = LibrariesSearch()
print(f'Found {libraries.count()}')

errors = []
for hit in libraries.source().scan():
    lib = Library.get_record(hit.meta.id)
    try:
        settings = lib.get('acquisition_settings')
        if settings:
            lib['serial_acquisition_settings'] = settings
            lib.update(lib, True, True, True)
            print(f"Updating library, pid: {lib.get('pid')}.")
    except Exception as err:
        print(f"Error: {err} with lib pid: {lib.get('pid')}")
        errors.append(lib.pid)

print(f"Libraries updated with {len(errors)} errors.")
print(errors)
```

### ILL Request

Write a script to add a default value for `loan_status`.

```python
import click
from rero_ils.modules.ill_requests.api import ILLRequest, ILLRequestsSearch

click.secho('Updating ill_requests loan_status...')
ill_without_loan_status = ILLRequestsSearch().exclude('exists', field='loan_status')
click.secho(f'Found {ill_without_loan_status.count()} ill_requests without loan status')

status_mapping = {
    "pending": "PENDING",
    "validated": "ITEM_ON_LOAN",
    "denied": "PENDING",
    "closed": "ITEM_RETURNED"
    }

errors = []
for hit in ill_without_loan_status.source().scan():
    ill = ILLRequest.get_record(hit.meta.id)
    try:
        status = ill.get("status")
        ill['loan_status'] = status_mapping[status]
        ill.update(ill, True, True, True)
        click.secho(f"Updating ill_request, pid: {ill.get('pid')}.")
    except Exception as err:
        click.secho(f"Error: {err} with ill_requests pid: {ill.get('pid')}")
        errors.append(ill.pid)

click.secho(f"Ill_requests updated with {len(errors)} errors.")
errors
for pid in errors:
    ILLRequest.get_record_by_pid(pid).delete(dbcommit=False, delindex=False)
    print(pid)
```

### remove old scheduler tasks
```python
from rero_ils.schedulers import current_scheduler
current_scheduler.remove('replace-idby-subjects-imported')
current_scheduler.remove('replace-idby-contribution')
current_scheduler.remove('replace-idby-subjects')
```

## `v16.x` --> `v17.0`

### Update entities

```bash
# update es mapping
poetry run invenio rero es index update-mapping

# rename contribution tables
poetry run invenio alembic upgrade a710021979fe

# move the contribution index into the entity index
poetry run invenio index create  -b rero_ils/modules/entities/mappings/v7/entities/entity-v0.0.1.json 'entities-entity-v0.0.1-20230516'
```
#### Aliases

```python
from invenio_search import current_search_client
current_search_client.indices.put_alias('entities-entity-v0.0.1-20230516', 'entities')
current_search_client.indices.put_alias('entities-entity-v0.0.1-20230516', 'entities-entity-v0.0.1')
```

#### Fixes PID doc_type for entity (cont->ent)

```python
from invenio_db import db
from invenio_pidstore.models import PersistentIdentifier, PIDStatus
PersistentIdentifier.query.filter_by(pid_type='cont').update({'pid_type': 'ent'})
db.session.commit()
```

Note: __remove the contributions es alias__

#### Fixes entities jsonschema

```python
from sqlalchemy import func
from rero_ils.modules.entities.api import Entity
from invenio_db import db
# Correct $schema for entities in db
old_schema = 'https://bib.rero.ch/schemas/contributions/contribution-v0.0.1.json'
schema = 'https://bib.rero.ch/schemas/entities/entity-v0.0.1.json'
count = Entity.model_cls.query.filter(Entity.model_cls.json['$schema'].as_string() == old_schema).update({"json": func.jsonb_set(Entity.model_cls.json, '{$schema}', f'"{schema}"')}, synchronize_session=False)

db.session.commit()
print(f"{count} updated entities")
```

```bash
poetry run invenio reroils index reindex -t ent
poetry run invenio reroils index run -c 7 -d
```

### Template entity migration
```bash
poetry run /network/nfs/data_ils/ils/scripts/entities.py reroils utils correct-templates -c -l <change_this_log_file>
```
Verify template `2015` is correct. (No contribution with entities having only `type`!)

### Document entity migration

```bash
index_name=`poetry run invenio rero es index info -i documents`
echo $index_name
poetry run invenio rero es index move -v documents $index_name documents-document-v0.0.1-20230531
poetry run invenio index delete $index_name
```

```bash
poetry run python  /network/nfs/data_ils/ils/scripts/entities.py reroils utils correct-documents -c -l <change_this_log_file>
```
#### Alternative approach on worker

```python
from rero_invenio_base.modules.tasks import run_on_worker
from rero_invenio_base.modules.utils import chunk
n = 1
with open('/network/nfs/data_ils/ils/scripts/entities.py') as f:
    src = f.read()
    for c in chunk([str(val) for val in Document.get_all_ids()], int(Document.count()/14.9)):
        run_on_worker.delay(src, 'do_documents', ids=c, logfile=f'/network/nfs/data_ils/ils/logs/create-authorized-access-points-2023-05-28-{n}.log', commit=True)
        n += 1
        print(f'start {n}')
```

### Delete old sync agents scheduler tasks and time stamps.
```python
from rero_ils.schedulers import current_scheduler
current_scheduler.remove('sync-agents')

from invenio_cache import current_cache
data = current_cache.get('timestamps')
data.pop('sync_agents')
current_cache.set(key='timestamps', value=data, timeout=0)
```


### Clean up

```bash
poetry run invenio index delete contributions-contribution-v0.0.1-20230116
```

## `v15.x` --> `v16.0`
1. update the es mapping : `poetry run invenio rero es index update-mapping`
1. add new 'pro_statistics_manager' role using CLI : 
     `poetry run invenio roles create -d 'Professional: Statistics manager' pro_statistics_manager`
1. ill request: `is_ill_pickup` and `ill_pickup_name` (new fields) -> There is a script alembic.

```bash
# fixes contributions alias by hand using elastic chrome extensions
# Note: not necessary done in the previous script poetry run invenio alembic upgrade add75cbcad66
poetry run invenio alembic upgrade  e3eb396b39bb
```

3. item operation history: change type of `trigger` to `keyword` (missing field definition). Reindex `operation_logs`.
```python
from invenio_search import current_search_client
def reindex(source, destination):
    res = current_search_client.reindex(
        body=dict(
            source=dict(
                index=source
            ),
            dest=dict(
                index=destination,
                version_type='external_gte'
            )
        ),
        wait_for_completion=False
    )
    return res['task']

def index_in_new(indices):
    tasks = []
    body = {
        "settings": {
        "number_of_shards": "8",
        "number_of_replicas": "1",
        "max_result_window": "100000"
    }}
    for index_name in indices:
        print(index_name)
        new_index_name = f'{index_name}-new'
        current_search_client.indices.create(new_index_name, body=body)
        tasks.append(reindex(index_name, new_index_name))
    return tasks

def remove_old(indices):
    for index_name in indices:
        current_search_client.indices.delete(index_name)
        print(f'{index_name} has been deleted')

def rename_to_old(indices):
    tasks = []
    body = {
        "settings": {
        "number_of_shards": "8",
        "number_of_replicas": "1",
        "max_result_window": "100000"
    }}
    for index_name in indices:
        print(index_name)
        new_index_name = f'{index_name}-new'
        current_search_client.indices.create(index_name, body=body)
        tasks.append(reindex(new_index_name, index_name))
    return tasks

# Execute one line after the other
# Get the list of the operation logs indices
indices = list(current_search_client.indices.get_alias('operation_logs').keys())
tasks = index_in_new(indices)
# Check for completion
[current_search_client.tasks.get(t).get('completed') for t in tasks]
remove_old(indices)
tasks = rename_to_old(indices)
[current_search_client.tasks.get(t).get('completed') for t in tasks]
remove_old([i+'-new' for i in indices])
```



## `v14.x` --> `v15.0`

### update ES mapping
```shell
poetry run invenio rero es index update-mapping
```
### run alembic migration scripts : 
```shell
poetry run invenio alembic upgrade
```
In case of error try

On the database: `update alembic_version set version_num='eec683a446e5' where version_num='e655021de0de';` and `update alembic_version set version_num='eec683a446e5' where version_num='8145a7cdef99';`. This should be done first on a test server.

```shell
poetry run invenio alembic upgrade 5f0b086e4b82
poetry run invenio alembic upgrade 8145a7cdef99
poetry run invenio alembic stamp 8145a7cdef99
```

### run command to assign permission to this new role using CLI command : 

```shell
poetry run invenio reroils fixtures import_role_policies data/role_policies.json
poetry run invenio reroils fixtures import_system_role_policies data/system_role_policies.json
```

### reindex the following indices in the new index (ES index side)

Easier with: https://github.com/rero/rero-invenio-base/pull/12 (`poetry run pip install git+https://github.com/rerowep/rero-invenio-base.git@wep-es-tasks`)

#### acq_orders-acq_order-v0.0.1
```shell
index_name=`poetry run invenio rero es index info -i acq_orders`
echo $index_name
poetry run invenio rero es index move acq_orders $index_name acq_orders-acq_order-v0.0.1-20230313
poetry run invenio index delete $index_name
```

#### items-item-v0.0.1
```shell
index_name=`poetry run invenio rero es index info -i items`
echo $index_name
poetry run invenio rero es index move items $index_name items-item-v0.0.1-20230313
poetry run invenio index delete $index_name
```

#### documents-document-v0.0.1
```shell
index_name=`poetry run invenio rero es index info -i documents`
echo $index_name
poetry run invenio rero es index move documents $index_name documents-document-v0.0.1-20230313
poetry run invenio index delete $index_name
```

#### patrons-patron-v0.0.1
```shell
index_name=`poetry run invenio rero es index info -i patrons`
echo $index_name
poetry run invenio rero es index move patrons $index_name patrons-patron-v0.0.1-20230313
poetry run invenio index delete $index_name
``` 

### items  (python reindexing serial and with requests)


#### Reindex Items with Requests
```python
from rero_ils.modules.loans.api import LoansSearch
from rero_ils.modules.items.api import Item
from rero_ils.modules.loans.models import LoanState

states = [
    LoanState.PENDING,
    LoanState.ITEM_AT_DESK,
    LoanState.ITEM_IN_TRANSIT_FOR_PICKUP,
    LoanState.ITEM_IN_TRANSIT_TO_HOUSE
]
item_requested_pids = set([hit.item_pid.value for hit in LoansSearch().filter('terms', state=states).source('item_pid').scan()])
for pid in item_requested_pids:
    rec = Item.get_record_by_pid(pid)
    rec.reindex()
```

#### Reindex Issues:

```python
from rero_invenio_base.modules.tasks import run_on_worker
from rero_invenio_base.modules.utils import chunk
from rero_ils.modules.items.api import ItemsSearch
code = '''
def reindex(_ids):
    from rero_ils.modules.items.api import Item
    n = 0
    errors = []
    for _id in _ids:
        try:
            doc = Item.get_record(_id)
            doc.reindex()
            n += 1
        except Exception as e:
            print('error', e)
            errors.append(_id)
    return (n, errors)
'''
def get_all_ids():
    search = ItemsSearch().filter('term', type='issue').source().scan()
    for hit in search:
        yield hit.meta.id

for c in chunk([str(val) for val in get_all_ids()], 500):
    run_on_worker.delay(code, 'reindex', c)
```


