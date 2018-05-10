# Software modules
This page compiles the essential information about the modules developed for this project.

***

## administration_console.py
System administration menu.
First download the user data dictionary with `get_user_dictionary` from `user_manager.py` and, if the script was executed as `__main__`, shows a menu which call those functions:

### new_user
`new_user()`
Drives the RFID reader to wait for a card uid. Then the reader is desactivated and the script looks for the captured uid on the local user data dictionary. If the uid is not registered, calls `new_user_entry()`, from `user_manager.py`, with hashed uid, user name, mail, phone, and telegram nick as parameters. If not, prints "Tag already exists".

### show_users
`show_users()`
Print the user data dictionary with all users, theyr hashed uids, names, mails, phones and telegram nicks.

Other auxiliar functions ...

### hasher
`hasher(srting)`
Returns a hashed string of the parameter `string` with sha256

### end_read
`end_read(signal, frame)`
Stops the RFID reader loop and clean the gpio pins when a Ctrl + C is captured.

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
Download the user data dictionary with `get_user_dictionary()` from `user_manager.py` drives the RFID reader and waits for detect uids. A first loop with `reset_reader_sentinel` destroy the `MFRC522` object, which controls the reader, and creates a new `MRC522` object before a uid has been detected, hashed and processed with the data base. This is because using others pins at the same script (in this case to control a door's lock and a LED) can generate errors in the reader communication. In a nested loop with `continue_reading` the script waits to detect a card without destroy and create the object because the script has not used another pin yet.

To control the reader loop and hash the captured uid use those functions:

### end_read
`end_read(signal, frame)`
Stops the RFID reader loop with `reset_reader_sentinel` and clean the gpio pins when a Ctrl + C is captured.

### hasher
`hasher(srting)`
Returns a hashed string of the parameter "string" with sha256

Then the script looks for the uid in the downloaded dictionary with this function:

### is_user_authorized
`is_user_authorized(hashed_uid)`
If a user uid is registered with the captured uid and his status is "AUTORIZADO" returns `true`

If returns `true` call `open_door()` and `new_log_entry(hashed_uid, user name, action description)` from `new_log_entry.py.`.

### open_door
`open_door()`
Activate the pins and wait 4 secs to desactivate (important to say that this code drives a relay activated at low lvl)

If `is_user_authorized` returns `flase`, does another comparation with this function:

### is_user_denied
`is_user_denied(hashed_uid)`
If a user uid is registered with the captured uid and his status is not "AUTORIZADO" returns `true`

If this one returns `true`, call `new_log_entry(hashed_uid, user name, action description)` from `new_log_entry.py.`, if not, calls `new_log_entry(hashed_uid, "unknow", action description)` from `new_log_entry.py.` and `brute_force_avoid()`

### brute_force_avoid
`brute_force_avoid()`
This function, which use <<sighing>> seven global variables, has been called `max_denies` times in `max_time` secs, 
stops the loop by `blocked_time` secs.
Also call `led_denial_blink()` each time `brute_force_avoid()` is called.

### led_denial_blink
`led_denial_blink()`
This function makes the LED blink

Developed by @LordMascachapas