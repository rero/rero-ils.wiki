# Migration workflow steps

## `v15.x` --> `v16.0`
1. add new 'pro_statistics_manager' role using CLI : 
     `invenio roles create -d 'Professional: Statistics manager' pro_statistics_manager`
2. run command to assign permission to this new role using CLI command : 
     `invenio reroils fixtures import_role_policies data/role_policies.json`

## `v14.x` --> `v15.0`

1. update ES mapping
2. run alembic migration scripts : `invenio alembic upgrade`
3. reindex all `Item` into a new index and switch new index with existing index. 
