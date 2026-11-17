### Index:
```bash
uv run invenio rero es snapshot list dockerprod1 |grep daily
uv run invenio rero es snapshot restore dockerprod1 XXXXXX
```

### Files [ubuntu@10.247.0.100](mailto:ubuntu@10.247.0.100)
```bash
rsync -avr --delete /network/nfs/files_prod/ /network/nfs/files/  --exclude=lost+found/
chown -R ubuntu:ubuntu /network/nfs/files/*
```

If the file path changes:
```phyton
from sqlalchemy import func
from invenio_db import db
from invenio_files_rest.models import FileInstance, Location

OLD = "/network/nfs/files"
NEW = "/network/nfs/ils_copy/invenio/files"

# 1. storage location (used for new files)
location = Location.query.filter_by(uri=OLD).one()
location.uri = NEW

# 2. path of each existing file
count = (
    FileInstance.query
    .filter(FileInstance.uri.like(f"{OLD}/%"))
    .update({FileInstance.uri: func.replace(FileInstance.uri, f"{OLD}/", f"{NEW}/")}, synchronize_session=False)
)
print("files updated:", count)   # should be 24684

db.session.commit()

# Check:
print(Location.query.all())
print(FileInstance.query.filter(FileInstance.uri.like(f"{OLD}/%")).count())   # 0
print(FileInstance.query.filter(FileInstance.uri.like(f"{NEW}/%")).count())
```

### DB ilstestdb
ssh root@10.247.5.12
/rero/scripts/backup/refresh_db_from_avensen_with_dump_from_data_dir.sh


### DB barnabe (old)
/rero/scripts/backup/refresh_db_from_avensen_to_data_dir.sh

### Corrections
```bash
uv run /network/nfs/data_ils/ils/scripts/correct.py reroils utils correct-wrong-pids -t notif -v -c
```

### Restart Scheduler
```bash
docker compose up -d
```

### Messages
```bash
uv run invenio reroils messages set footer info `date +'%d-%m-%Y'`
```