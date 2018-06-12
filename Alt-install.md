## requirements

- git
- python
- pyenv, virtualenvwrapper
- docker
- docker-compose

## installation

1. `pyenv shell 3.6`
1. `pyenv virtualenvwrapper`
1. `mkvirtualenv reroils-app`
1. `cdvirtualenv`
1. `mkdir src`
1. `cd src`
1. `git clone` the `reroils-app` repository
1. `cd reroils-app`
1. `pip install -r requirements-devel.txt`
1. `pip install -e .[all]`
1. `cdvirtualenv var/instance/static`
1. `invenio npm`
1. `npm install -g --prefix $VIRTUAL_ENV npm`
1. `npm install -g --prefix ${VIRTUAL_ENV} r node-sass clean-css clean-css-cli requirejs uglify-js`
1. `npm install`
1. `invenio collect`
1. `invenio assets build`
1. `cdvirtualenv`
1. docker:
    1. write a `docker-compose.yml` file for postgresql, redis, elasticsearch and rabbitmq ([exmaple](#docker-compose)).
    1. save it into the `virtualenv`
    1. set the ENV VARS into the `preactivate`, `predeactivate`, `postactivate` and `postdeactivate` files ([see #env-vars](#env-vars)).
1. `docker-compose up`
1. `invenio run`
1. start celery from the python virtualenv: `celery -A invenio_app worker`
1. `./src/reroils-app/development/docker/populate.sh`

## docker-compose

```
# -*- coding: utf-8 -*-
#
# This file is part of Invenio.
# Copyright (C) 2015, 2016, 2017 RERO.
#
# Invenio is free software; you can redistribute it
# and/or modify it under the terms of the GNU General Public License as
# published by the Free Software Foundation; either version 2 of the
# License, or (at your option) any later version.
#
# Invenio is distributed in the hope that it will be
# useful, but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU
# General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with Invenio; if not, write to the
# Free Software Foundation, Inc., 59 Temple Place, Suite 330, Boston,
# MA 02111-1307, USA.
#
# In applying this license, RERO does not
# waive the privileges and immunities granted to it by virtue of its status
# as an Intergovernmental Organization or submit itself to any jurisdiction.

postgresql:
  restart: "unless-stopped"
  image: postgres
  environment:
    - POSTGRES_USER=reroils
    - POSTGRES_DB=reroils
    - POSTGRES_PASSWORD=dbpass123
  ports:
    - "25432:5432"

redis:
  restart: "unless-stopped"
  image: redis
  ports:
    - "26379:6379"

elasticsearch:
  restart: "unless-stopped"
  image: elasticsearch:2
  # dockerfile: Dockerfile_elastic
  ports:
    - "29200:9200"
    - "29300:9300"

rabbitmq:
  restart: "unless-stopped"
  image: rabbitmq:3-management
  ports:
    - "25672:5672"
```

## env-vars

### postactivate

```
#!/bin/bash
# This hook is sourced after this virtualenv is activated.
export FLASK_DEBUG=1
export INVENIO_SEARCH_ELASTIC_HOSTS='localhost:29200'
export INVENIO_SQLALCHEMY_DATABASE_URI=postgresql+psycopg2://reroils:dbpass123@localhost:25432/reroils
export INVENIO_CELERY_BROKER_URL=amqp://guest:guest@localhost:25672//
export INVENIO_CELERY_RESULT_BACKEND=redis://localhost:26379/1
export INVENIO_CACHE_REDIS_URL='redis://localhost:26379/1'
export INVENIO_ACCOUNTS_SESSION_REDIS_URL='redis://localhost:26379/0'
export INVENIO_DB_VERSIONING=0
export INVENIO_MAIL_SUPPRESS_SEND=0
export INVENIO_MAIL_SERVER='smtp.vsnet.ch'
export INVENIO_SECURITY_EMAIL_SENDER='noreply@rero.ch'
```

### predeactivate

```
#!/bin/bash
# This hook is sourced before this virtualenv is deactivated.

unset FLASK_DEBUG
unset INVENIO_SEARCH_ELASTIC_HOSTS
unset INVENIO_SQLALCHEMY_DATABASE_URI
unset INVENIO_CELERY_BROKER_URL
unset INVENIO_CELERY_RESULT_BACKEND
unset INVENIO_CACHE_REDIS_URL
unset INVENIO_ACCOUNTS_SESSION_REDIS_URL
unset INVENIO_DB_VERSIONING
unset INVENIO_MAIL_SUPPRESS_SEND
unset INVENIO_MAIL_SERVER
unset INVENIO_SECURITY_EMAIL_SENDER
```
