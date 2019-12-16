## Translations

There's three different projects in *Transifex*:
1. [reroils](https://www.transifex.com/rero/reroils/dashboard/):
    1. [ILS messages](https://www.transifex.com/rero/reroils/rero-ils-translations-messages-pot--dev/).
1. [rero-ils-ui](https://www.transifex.com/rero/rero-ils-ui/dashboard/)
    1. [Professional interface](https://www.transifex.com/rero/rero-ils-ui/projects-admin-src-app-translate-i18n-en-us-json--dev/).
    1. [Public search](https://www.transifex.com/rero/rero-ils-ui/projects-public-search-src-app-translate-i18n-en-us-json--dev/).
1. [ng-core](https://www.transifex.com/rero/ng-core/dashboard/)
    1. [`ng-core` messages](https://www.transifex.com/rero/ng-core/projects-rero-ng-core-src-lib-translate-i18n-en-us-json--dev/).

### Extract messages

When your commit is ready to be reviewed and/or tested by the PO group, do not
forget to extract new strings to be translated.

If you're in a python module (ie `rero_ils`):

    pipenv run python setup.py extract_messages

If you're in an angular project (ie `rero-ils-ui` or `ng-core`)

    npm run extract_messages

As your commit will be integrated into the `dev` branch, **the new strings will
be synched to Transifex automatically**.

### Get the translations

#### Automatically

When all the strings for a given language are translated AND revised, Transifex
opens a PR against the `dev` branch with the new translated strings. This PR
will have to be integrated by a human operator.

#### Manually

In case you want to check your translation directly, you can use these commands:

```bash
# Update all translation catalogs
pipenv run python setup.py update_catalog
# Then update yourself .pot files with new translation strings
# And compile translated strings to generate .po files
pipenv run python setup.py compile_catalog
# Finally update static files
pipenv run invenio collect
```
