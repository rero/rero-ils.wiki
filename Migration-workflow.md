# Migration workflow steps

## `v14.x` --> `v15.0`

* update ES mapping
* run alembic migration scripts : `invenio alembic upgrade`
* reindex all `Item` into a new index and switch with existing index. 
