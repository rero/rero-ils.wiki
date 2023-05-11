# Migration workflow steps

## `v15.x` --> `v16.0`
1. add new 'pro_statistics_manager' role using CLI : 
     `poetry run invenio roles create -d 'Professional: Statistics manager' pro_statistics_manager`
2. ill request: `is_ill_pickup` and `ill_pickup_name` (new fields) -> There is a script alembic.
3. item operation history: change type of `trigger` to `keyword` (missing field definition). Reindex `operation_logs`.

### Draft

## `v16.x` --> `v17.0`

```bash
poetry run invenio rero es index update-mapping
index_name=`poetry run invenio rero es index info -i contributions`
echo $index_name
poetry run invenio rero es index move entities $index_name entities-entity-v0.0.1-20230511 -v

poetry run invenio alembic upgrade a710021979fe
```

```python
PersistentIdentifier.query.filter_by(pid_type='cont').update({'pid_type': 'ent'})
```

```bash
poetry run python  /network/nfs/data_ils/ils/scripts/entities.py reroils utils create-authorized-access-points -v

# fixes contributions alias by hand using elastic chrome extensions
# Note: not necessary done in the previous script poetry run invenio alembic upgrade add75cbcad66
poetry run invenio alembic upgrade  e3eb396b39bb
```

```
# Correct $schema for entities
for idx, pid in enumerate(Entity.get_all_pids(), 1):
    print(idx, pid)
    ent = Entity.get_record_by_pid(pid)
    ent['$schema'] = 'https://bib.rero.ch/schemas/entities/entity-v0.0.1.json'
    ent.update(data=ent, dbcommit=True, reindex=True)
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


