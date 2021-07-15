Custom variables can be set to overwrite sleeks default behavior.
### Custom files
`SLEEK_CUSTOM_FILE`: If set to a file path (e.g. `/home/$USER/todo.txt`) sleek will be forced to use this file only. Manual changes using the GUI will be ignored. Also will this file be added to the persisted files in the `user-preferences.json` file.

Custom files can also be set by command line parameter: `./sleek-1.0.9.AppImage /path/to/file/todo.txt`