# Software modules
This page compiles the essential information about the modules developed for this project.

***

## admin_manager.py
System administration menu.

Developed by @LordMascachapas.

***

## google_api_connector.py
In charge of the Google API connections.
At first execution generates a `credentials.json` to set a connection to Google API with de data available in `client_secret.json`.
### insert_user
`insert_user(uid_hashed, status="NONE", name="NONE", email="NONE", phone="NONE", telegram_name="NONE")`

Uploads a new user data to the users spreadsheet hosted in Google Drive. 
Returns True on success.

### get_users_json
`get_users_json()`

connects to the Google Spreadsheets API and claims the list of users and their data, then generates a JSON file and returns the resulting dictionary.

### save_log
`save_log()`

Connects to the Google Spreadsheets API and appends the `log.json` content to the log spreadsheet. After that, deletes `log.json`. Returns True on success.

### Calling from command line
`--update_log`
executes `save_log()`

Developed by @nestoroa

***

## reader.py

Developed by @LordMascachapas