# Development environment

:warning: **Complete here with requirements (pyenv, nvm) and /var/ils/invenio.cfg, .env, directory structure and bootstrap/setup, pipenv sync --dev, script server**

# Reinstall development environment

We consider `rero-ils` project is located in **/home/user/rero/rero-ils** directory.

First we flush RERO Docker environment:

```bash
cd /home/user/rero/rero-ils
docker-compose down
docker rmi `docker images|grep rero| tr -s " "| cut -d " " -f 3` --force
docker volume prune --force
```

Then flush your pipenv installation:

```
pipenv --rm
```

And bootstrap a new environment (~3 min):

```bash
./scripts/bootstrap
```

Setup it (~23 min with -d, ~10 min without):

```bash
# To avoid some warning during setup
export PIPENV_QUIET=1
# -w reduces warnings, -P uses local persons and -d loads big data for deployment
docker-compose up -d && ./docker/wait-for-services.sh && pipenv run setup -w -P -d
```

And finally launch server:

```bash
./scripts/server
```

https://localhost:5000 and https://localhost:5000/professional/ should be available.

# Tips & tricks

:warning: **complete here with `raise(error)` tip**