# Migration workflow steps

## `v15.x` --> `v16.0`
1. add new 'pro_statistics_manager' role using CLI : 
     `invenio roles create -d 'Professional: Statistics manager' pro_statistics_manager`


## `v14.x` --> `v15.0`

1. update ES mapping
```shell
poetry run invenio rero es index update-mapping
```
1. run alembic migration scripts : 
```shell
invenio alembic upgrade
```
1. run command to assign permission to this new role using CLI command : 
    1. `invenio reroils fixtures import_role_policies data/role_policies.json`
    1. `invenio reroils fixtures import_system_role_policies data/system_role_policies.json`
1. reindex all `Item` into a new index and switch new index with existing index.
```shell
```
1. reindex the following indices in the new index (ES index side)
    1. acq_order_lines-acq_orders-acq_order-v0.0.1
    1. documents-document-v0.0.1
    1. patrons-patron-v0.0.1
    1. items-item-v0.0.1
1. items  (python reindexing serial and with requests)
1. patron_transactions.library (update + reindexing)
1. reset password?

