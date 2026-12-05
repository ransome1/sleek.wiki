This page lists sleek's settings. Most of them can be changed in the Settings dialog. Open it with `Ctrl/Cmd + ,` or from the sleek menu.

Some settings are not in the user interface. They can only be set in [sleek's config file](https://github.com/ransome1/sleek/wiki/User-data-folder-location). They are marked "Config file only" in the **Where to change it** column.

The **Key** column is the name the setting is stored under in the config file.

## Todo creation

| Setting | Key | Default | What it does | Where to change it |
| --- | --- | --- | --- | --- |
| Append creation date when todo is created | `appendCreationDate` | `false` | Adds today's date as the creation date to new todos that do not have one. See [creation dates](https://github.com/ransome1/sleek/wiki/Available-todo.txt-attributes-and-extensions#creation-dates). | Settings dialog |
| Multi-line text creates separate todos | `bulkTodoCreation` | `false` | When you add text with several lines, each line becomes its own todo. See [bulk todo creation](https://github.com/ransome1/sleek/wiki/Multi%E2%80%90line-text-field#bulk-todo-creation). | Settings dialog |

## File handling

| Setting | Key | Default | What it does | Where to change it |
| --- | --- | --- | --- | --- |
| Protect todos from data loss if sleek crashes during a save | `enableSafeWrites` | `true` | sleek writes to a temporary copy first and keeps a backup, so your todo file is not damaged if the app crashes while saving. Not used in Mac App Store builds. See [safe writes](https://github.com/ransome1/sleek/wiki/Safe-writes). | Settings dialog |
| Undo history limit | `undoHistoryLimit` | `10` (steps) | Sets how many steps undo and redo can go back and forward. `0` turns undo off. See [undo and redo](https://github.com/ransome1/sleek/wiki/Undo-and-redo). | Config file only, not in the user interface |
| Chokidar options | `chokidarOptions` | `{"awaitWriteFinish": {"stabilityThreshold": 100, "pollInterval": 100}}` | Expects: `object`.<br>Introduced: `v2.0.13`.<br>In certain cases, when files are synchronized using tools like Syncthing or Dropbox, the synchronization process may erroneously appear as a file deletion. sleek is incorporating chokidar as filewatcher. This setting allows you to apply all available chokidar options. To learn how and when to change these settings, please to this [documentation](https://github.com/paulmillr/chokidar?tab=readme-ov-file#performance). | Config file only, not in the user interface |

## Dates

| Setting | Key | Default | What it does | Where to change it |
| --- | --- | --- | --- | --- |
| Convert relative dates to absolute dates | `convertRelativeToAbsoluteDates` | `true` | When a todo is saved, date words such as "tomorrow" are replaced with the actual date. | Settings dialog |
| Use human friendly dates | `useHumanFriendlyDates` | `false` | Shows due and threshold dates as words such as "today", "tomorrow" or "next week" instead of calendar dates. See [human friendly dates](https://github.com/ransome1/sleek/wiki/Human-friendly-dates). | Settings dialog |
| First day of the week | `weekStart` | `1` (Monday) | Sets which day starts the week for date pickers and for "this week" date labels. The options are Monday, Saturday and Sunday. | Settings dialog |

## Notifications

| Setting | Key | Default | What it does | Where to change it |
| --- | --- | --- | --- | --- |
| Send notifications | `notificationsAllowed` | `true` | Lets sleek show desktop notifications for todos that have a due date. | Settings dialog |
| Notification threshold | `notificationThreshold` | `2` (days) | Sets how many days before a due date sleek starts notifying you about a todo. Range: 0 to 10 days. See [notification threshold](https://github.com/ransome1/sleek/wiki/Notifications-and-badges#notification-threshold). | Settings dialog |

## Visibility

| Setting | Key | Default | What it does | Where to change it |
| --- | --- | --- | --- | --- |
| Completed todos | `showCompleted` | `true` | Shows completed todos in the list. Turn it off to hide them. | Drawer: Filter tab |
| Hidden todos | `showHidden` | `false` | Shows todos marked as hidden with `h:1` in the list. See [hidden todos](https://github.com/ransome1/sleek/wiki/Hidden-todos-(h:)). | Drawer: Filter tab |
| Show attributes from hidden todos in drawer | `showAttributesFromHiddenTodosInDrawer` | `true` | Keeps attributes, such as contexts and projects, that only appear in hidden todos visible in the drawer. | Drawer: Filter tab |
| Threshold date in the future | `thresholdDateInTheFuture` | `true` | Shows todos whose threshold date is still in the future. Turn it off to hide them until that date. | Drawer: Filter tab |
| Due date in the future | `dueDateInTheFuture` | `true` | Shows todos whose due date is still in the future. Turn it off to hide them until that date. | Drawer: Filter tab |

## Sorting

| Setting | Key | Default | What it does | Where to change it |
| --- | --- | --- | --- | --- |
| Order todos as they appear in the file | `fileSorting` | `false` | Shows todos in the same order as the todo.txt file. When this is on, the sorting list is hidden. | Drawer: Sorting tab |
| Move completed tasks to the end of the list | `sortCompletedLast` | `false` | Moves completed todos to the end of each group. This setting only appears when "Order todos as they appear in the file" is off. | Drawer: Sorting tab |

When "Order todos as they appear in the file" is off, a sorting list is shown below the settings. Use the arrows to change the order in which attributes are sorted. Use the sort icon to reverse the sort for an attribute.

## Appearance

| Setting | Key | Default | What it does | Where to change it |
| --- | --- | --- | --- | --- |
| Theme | `colorTheme` | `"system"` (follow system) | Chooses light or dark colors, or follows your system setting. The options are Follow system, Light and Dark. | Settings dialog |
| Compact view | `compact` | `false` | Shows the interface in a more compact layout. You can also toggle it from the View menu. | Settings dialog |
| Zoom | `zoom` | `100` (percent) | Makes the interface bigger or smaller. Range: 50% to 150%, in steps of 10%. | Settings dialog |
| Disable animations | `disableAnimations` | `false` | Turns off animations in the interface. | Settings dialog |
| Language | `language` | No stored default. sleek sets it to your system's two-letter language code (for example `en`) when the interface loads, if no language is stored | Changes the language of the interface. On first start, sleek uses your system language. | Settings dialog |
| Exclude lines with prefix | `excludeLinesWithPrefix` | `null` | Expects: `Array`.<br>Introduced: `v2.0.10`.<br>This attribute can be used to exclude lines in the todo.txt file from being parsed. If you utilize comments in your todo.txt file, you can make sure these will not be parsed in sleek. An example for a todo.txt file with comments:<br>`## commented line, which must not be parsed by sleek`<br>`(A) An actual todo, which should be +parsed`<br>To exclude the first line set `"excludeLinesWithPrefix": ['##']` | Config file only, not in the user interface |
| Show file tabs | `showFileTabs` | `true` | Shows a tab for each open todo file. You can also toggle it from the View menu, which only appears when at least one file is open. | View menu |

## Window and tray

| Setting | Key | Default | What it does | Where to change it |
| --- | --- | --- | --- | --- |
| Show menu bar | `menuBarVisibility` | `true` | Shows or hides the menu bar. This setting is not shown on macOS. | Settings dialog |
| Minimize to tray instead of quitting application | `tray` | `false` | When you close the window, sleek keeps running in the system tray instead of quitting. | Settings dialog |
| Invert color of the tray icon | `invertTrayColor` | `false` | Switches the tray icon to the opposite of the system color theme. Only shown when "Minimize to tray instead of quitting application" is on. | Settings dialog |
| Start application minimized to tray | `startMinimized` | `false` | sleek starts in the tray without opening the window. Only shown when "Minimize to tray instead of quitting application" is on. | Settings dialog |

## Privacy

| Setting | Key | Default | What it does | Where to change it |
| --- | --- | --- | --- | --- |
| Allow Matomo analytics | `matomo` | `false` | Turns Matomo analytics on or off. See the [privacy policy](https://github.com/ransome1/sleek/blob/main/PRIVACY.md). | Settings dialog |
