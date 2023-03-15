# Migration workflow steps

## `v15.x` --> `v16.0`
1. add new 'pro_statistics_manager' role using CLI : 
     `invenio roles create -d 'Professional: Statistics manager' pro_statistics_manager`


## `v14.x` --> `v15.0`

### update ES mapping
```shell
poetry run invenio rero es index update-mapping
```
### run alembic migration scripts : 
```shell
poetry run invenio alembic upgrade
```
### run command to assign permission to this new role using CLI command : 

```shell
poetry run invenio reroils fixtures import_role_policies data/role_policies.json
poetry run invenio reroils fixtures import_system_role_policies data/system_role_policies.json
```

### reindex all `Item` into a new index and switch new index with existing index.

Easier with: https://github.com/rero/rero-invenio-base/pull/12 (`poetry run pip install git+https://github.com/rerowep/rero-invenio-base.git@wep-es-tasks`)
```shell
index_name=`poetry run invenio rero es index info -i items`
echo $index_name
poetry run invenio rero es index move items $index_name items-item-v0.0.1-20230313
poetry run invenio index delete items-item-v0.0.1-20230313
```
### reindex the following indices in the new index (ES index side)

#### acq_orders-acq_order-v0.0.1
```shell
index_name=`poetry run invenio rero es index info -i acq_orders`
echo $index_name
poetry run invenio rero es index move acq_orders $index_name acq_orders-acq_order-v0.0.1-20230313
poetry run invenio index delete acq_orders-acq_order-v0.0.1-20230313
```

#### documents-document-v0.0.1
```shell
index_name=`poetry run invenio rero es index info -i documents`
echo $index_name
poetry run invenio rero es index move documents $index_name documents-document-v0.0.1-20230313
poetry run invenio index delete documents-document-v0.0.1-20230313
```

#### patrons-patron-v0.0.1
```shell
index_name=`poetry run invenio rero es index info -i patrons`
echo $index_name
poetry run invenio rero es index move patrons $index_name patrons-patron-v0.0.1-20230313
poetry run invenio index delete patrons-patron-v0.0.1-20230313
``` 
### patron_transactions.library (update + reindexing)
```shell
poetry run invenio reroils index reindex -i patron_transactions`
poetry run invenio reroils index runindex
``` 

### items  (python reindexing serial and with requests)


#### Reindex Items with Requests
```python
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
### reset password?

