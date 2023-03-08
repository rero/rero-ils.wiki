# Migration workflow steps

## `v15.x` --> `v16.0`
1. add new 'pro_statistics_manager' role using CLI : 
     `invenio roles create -d 'Professional: Statistics manager' pro_statistics_manager`


## `v14.x` --> `v15.0`

1. update ES mapping
1. run alembic migration scripts : `invenio alembic upgrade`
1. run command to assign permission to this new role using CLI command : 
  - `invenio reroils fixtures import_role_policies data/role_policies.json`
  - `invenio reroils fixtures import_system_role_policies data/system_role_policies.json`
1. reindex all `Item` into a new index and switch new index with existing index. 
