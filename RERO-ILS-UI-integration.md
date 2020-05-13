# RERO-ILS-UI integration

## Latest version
To install latest version published on npm:

`cd path/to/invenio/instance/folder/static`

`npm install @rero/rero-ils-ui@latest`

## From a PR

### In RERO-ILS-UI

`git checkout rero/pr/xxx`

`npm install`

`npm run pack`

Copy path/to/rero-rero-ils-ui-0.0.x.tgz

### In RERO-ILS

`poetry run bootstrap -t path/to/rero-rero-ils-ui-0.0.x.tgz`
