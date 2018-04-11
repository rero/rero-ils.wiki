
## Translations

In each modules, do:

1. Warn the translators, if needed.
1. Pull the modifications from transifex: `tx pull`.
1. Update catalog: `python setup.py update_catalog`
1. Extract message: `python setup.py extract_messages`
1. Update catalog: `python setup.py update_catalog`
1. Compile the catalog: `python setup.py compile_catalog`
1. Push the extracted message: `tx push -st` (`-s` for source, `-t` for translations)
1. Commit the changes

For `angular` modules, the tools and workflow are different [TODO].
