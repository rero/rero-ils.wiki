
## Translations

In each modules, do:

*Depending on your local installation, you may prefix the following commands with `pipenv run`.*

1. Warn the translators, if needed.
1. Pull the modifications from transifex: `tx pull`.
1. Update catalog: `python setup.py update_catalog`
1. Extract message: `python setup.py extract_messages`
1. Update catalog: `python setup.py update_catalog`
1. Compile the catalog: `python setup.py compile_catalog`
1. Push the extracted message: `tx push -st` (`-s` for source, `-t` for translations)
1. Commit the changes

For `angular` modules, the tools and workflow are different [TODO].

:warning: Don't forget to clean the fuzzy messages before `tx push`. Below an handy command to do that:

`find rero_ils/translations/ -type f -print0 | xargs -0 sed -i 's/\#, fuzzy//g'`
