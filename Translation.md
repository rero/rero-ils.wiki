
## Translations

There's two resources for the `rero-ils` project on *Transifex*:
1. `rero-ils-messages`, which corresponds to the python modules.
1. `rero-ils-ui-messages`, which corresponds to the angular application.

### Set your environnment

1. Create an API Token on transifex, and save this token in your password manager.
1. Create a `.transifexrc` file in your user directory:

   ```
    [https://www.transifex.com]
    api_hostname = https://api.transifex.com
    hostname = https://www.transifex.com
    password = [your-token] 
    username = api
   ```

### `rero-ils-messages`

1. Make sure you're in the `rero_ils` directory.
1. Pull the modifications from transifex: `pipenv run tx pull` (you can force to pull all languages with `-f`).
1. Update catalog: `pipenv run python setup.py update_catalog`.
1. Extract message: `pipenv run python setup.py extract_messages`.
1. Update catalog: `pipenv run python setup.py update_catalog`.
1. Compile the catalog: `pipenv run python setup.py compile_catalog`.
1. Push the extracted message: `pipenv run tx push -st` (`-s` for source, `-t` for translations).
1. The translations have to be done on the transifex web interface.
1. Pull the last modifications, update catalog and compile catalog.
1. Find all `fuzzy` string in the translations files, and remove them if there's no issue. Presence of such messages will make the tests fail.
1. Commit the changes and push them on github.

### `rero-ils-ui-messages`

1. Make sure you're in the `rero_ils/ui` directory.
1. Pull the modifications from transifex: `pipenv run tx pull` (you can force to pull all languages with `-f`).
1. Update catalog: `pipenv run npm run update_catalog`.
1. Extract message: `pipenv run npm run extract_messages`.
1. Update catalog: `pipenv run npm run update_catalog`.
1. Push the extracted message: `pipenv run tx push -st` (`-s` for source, `-t` for translations).
1. The translations have to be done on the transifex web interface.
1. Pull the last modifications, update catalog and compile catalog.
1. Find all `fuzzy` string in the translations files, and remove them if there's no issue. Presence of such messages will make the tests fail.
1. Commit the changes and push them on github.

