# Migration workflow steps

## `v14.x` --> `v15.0`

1. update ES mapping
2. run alembic migration scripts : `invenio alembic upgrade`
3. reindex all `Item` into a new index and switch new index with existing index. 
