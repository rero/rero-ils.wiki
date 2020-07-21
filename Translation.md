## Translations

:warning: This is not relevant anymore. Search on our [developer-resource][1] project.

There's three different projects in *Transifex*:

1. [reroils](https://www.transifex.com/rero/reroils/dashboard/):
    - [ILS messages](https://www.transifex.com/rero/reroils/rero-ils-translations-messages-pot--dev/).
1. [rero-ils-ui](https://www.transifex.com/rero/rero-ils-ui/dashboard/)
    - [Professional interface](https://www.transifex.com/rero/rero-ils-ui/projects-admin-src-app-translate-i18n-en-us-json--dev/).
    - [Public search](https://www.transifex.com/rero/rero-ils-ui/projects-public-search-src-app-translate-i18n-en-us-json--dev/).
1. [ng-core](https://www.transifex.com/rero/ng-core/dashboard/)
    - [`ng-core` messages](https://www.transifex.com/rero/ng-core/projects-rero-ng-core-src-lib-translate-i18n-en-us-json--dev/).

## What should I do when I open a PR?

:warning: **To EACH PR, you need to add your new strings:**

1. [Extract messages](#extract-messages).
1. [Update catalog](#update-catalog).
1. Look for [fuzzy strings](#fuzzy-strings), and if any, resolve it.

### Extract messages

When your commit is ready to be reviewed and/or tested by the PO group, do not
forget to extract new strings to be translated.

If you're in a python module (ie `rero_ils`):

    poetry run python setup.py extract_messages

The strings will be added to the `rero-ils/translations/messages.pot` file.
Check the changes with `git diff`, to be sure that you got what you expected.

If you're in an angular project (ie `rero-ils-ui` or `ng-core`)

    npm run extract_messages

The strings will be added to the
`rero-ils-ui/projects/admin/src/app/translate/i18n/en_US.json` file. Check the
changes with `git diff`, to be sure that you got what you expected.

As your commit will be integrated into the `dev` branch, **the new strings will
be synched to Transifex automatically**.

### Update catalog

Updating catalogs means that the translations files (for each language) are
compared to the source file and updated accordingly (new strings or strings
that have been changed).

If you're in a python module (ie `rero_ils`):

    poetry run python setup.py update_catalog 

If you're in an angular project (ie `rero-ils-ui` or `ng-core`)

    npm run update_catalog

### Fuzzy strings

This concerns only python module, such as `rero_ils`, fuzzy matching being a
BabelEx feature. From [BabelEx documentation](https://pythonhosted.org/Flask-BabelEx/):

> Afterwards [updating catalogs] some strings might be marked as fuzzy (where
> it tried to figure out if a translation matched a changed key). If you have
> fuzzy entries, make sure to check them by hand and remove the fuzzy flag
> before compiling.

The tests and Travis will fail if there's fuzzy strings in your source and
translation files. So you need to resolve them. You'll get fuzzy strings,

1. If you've updated (correct a typo) an existing string in the source. In this
   case, fuzzy matching is a nice feature, as it helps to keep the already
   existing translation.
1. If you've added new strings to be translated AND babelEx automatically found
   fuzzy matching translations. In this case, fuzzy matching is not always
   relevant, as it could create many faulty translations.

Most of the time, you will have to check these fuzzy strings, remove the faulty
translations (if any) and the fuzzy comment (`# fuzzy`). You need to do it in
every translation files, for every language. **Especially if you updated
existing strings.**

Sometimes, though, there's too many fuzzy strings. Then you can try to update
catalogs without fuzzy matching:

    poetry run python setup.py update_catalog --no-fuzzy-matching

**Doing so, if you've updated existing strings, their translations will be
removed in the translation files, and then on Transifex.**

### Get the translations

Once strings have been translated on Transifex, they need to be merged into the
git projects.

#### Automatically

When all the strings for a given language are translated AND revised, Transifex
opens a PR against the `dev` branch with the new translated strings. This PR
will have to be integrated by a human operator.

#### Manually

In case you want to check your translation directly, you can use these commands:

```bash
# Update all translation catalogs
poetry run python setup.py update_catalog
# Then update yourself .pot files with new translation strings
# And compile translated strings to generate .po files
poetry run python setup.py compile_catalog
# Finally update static files
poetry run invenio collect
```

[1]: https://github.com/rero/developer-resources/blob/master/translation/README.md
