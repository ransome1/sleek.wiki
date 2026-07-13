sleek utilizes configuration files for the permanent storage of data on the hard drive, and it's worth noting that these storage locations vary across different operating systems.
* Windows: `C:\Users\[YOUR_USERNAME]\AppData\Roaming\sleek\userData`
* macOS: `~/Library/Application Support/sleek/userData`
* Linux: `~/.config/sleek/userData`
* Flatpak: `~/.var/app/com.github.ransome1.sleek/config/sleek/userData/config.json`

Here you will find 3 files:
- `config.json` (User configuration)
- `colors.json` ([Customizable colors](https://github.com/ransome1/sleek/wiki/Customizable-colors-in-sleek))
- `filters.json` ([Saved filters](https://github.com/ransome1/sleek/wiki/Search-filters))
- `notifiedTodoObjects.json` ([Hashes of todos with the purpose of preventing duplicate notifications](https://github.com/ransome1/sleek/wiki/Notifications-and-badges#prevention-of-duplicate-notifications))