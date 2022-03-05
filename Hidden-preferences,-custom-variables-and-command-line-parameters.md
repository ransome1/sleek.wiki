## Hidden preferences
These preferences can be changed in `user-preferences.json` which is located in your user data folder. For example on a Mac this is in `/home/$USER/Application Support/sleek`

### Append start date on todo creation
Per default sleek will append a start date (today's date) to a new todo. Setting this to false will prevent this.

`appendStartDate`: Boolean (default: false)

### Auto update for AppImage container of sleek
If you use the AppImage of sleek, this feature will check if there are new releases on app start. Set this to `false` if you don't wish sleek to automatically update.
`autoUpdate`: Boolean (default: true)

## Custom environment variables
Custom environment variables can be set to overwrite sleeks default behaviour.
### Custom files
`SLEEK_CUSTOM_FILE`: If set to a file path (e.g. `/home/$USER/todo.txt`) sleek will be forced to use this file only. Manual changes using the GUI will be ignored. Also will this file be added to the persisted files in the `user-preferences.json` file.

Custom files can also be set by command line parameter: `./sleek-1.0.9.AppImage /path/to/file/todo.txt`

### Multiple instances
`SLEEK_MULTIPLE_INSTANCES`: If set to `true` sleek will open new instances everytime it is opened. The default behaviour is that only one instance can be active at a time.

### Environments
There are 3 environments used in sleek. If `NODE_ENV` is set to `production` sleek will operate as intended for regular use. If set to `development` no tracking will be done and Chromiums developer tools will open on each start. Also userData will be stored in a separate folder `sleek_development`. Set to `testing` sleek will start in regular fashion but no preferences will be saved. The latter is only intended to be used for automated testing.