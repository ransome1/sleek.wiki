Custom variables can be set to overwrite sleeks default behaviour.
### Custom files
`SLEEK_CUSTOM_FILE`: If set to a file path (e.g. `/home/$USER/todo.txt`) sleek will be forced to use this file only. Manual changes using the GUI will be ignored. Also will this file be added to the persisted files in the `user-preferences.json` file.

Custom files can also be set by command line parameter: `./sleek-1.0.9.AppImage /path/to/file/todo.txt`

### Multiple instances
`SLEEK_MULTIPLE_INSTANCES`: If set to `true` sleek will open new instances everytime it is opened. The default behaviour is that only one instance can be active at a time.

### Environments
There are 3 environments used in sleek. If `NODE_ENV` is set to `production` sleek will operate as intended for regular use. If set to `development` no tracking will be done and Chromiums developer tools will open on each start. Also userData will be stored in a separate folder `sleek_development`. Set to `testing` sleek will start in regular fashion but no preferences will be saved. The latter is only intended to be used for automated testing.