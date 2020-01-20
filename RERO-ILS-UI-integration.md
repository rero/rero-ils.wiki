# RERO-ILS-UI integration
## Latest version
To install latest version published on npm:

`cd path/to/invenio/instance/folder/static`

`npm install @rero/rero-ils-ui@latest`

## From a PR
1. In RERO-ILS-UI

`git checkout rero/pr/xxx`

`npm install`

`npm run pack`

Copy path/to/rero-rero-ils-ui-0.0.x.tgz

2. In RERO-ILS
`./scripts/bootstrap -t path/to/rero-rero-ils-ui-0.0.x.tgz`