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

### DB ilstestdb
ssh root@10.247.5.12
/rero/scripts/backup/refresh_db_from_avensen_with_dump_to_data_dir.sh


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