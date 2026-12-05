> **Version History:**
> - Introduced in v2.3.0

Undo brings back the previous state of the active todo file. Redo re-applies a change you undid. Use them to fix a mistake without editing the file by hand.

## Keyboard shortcuts

| Function  | Windows & Linux | macOS |
| ------------- | ------------- | ------------- |
| Undo | Ctrl + Z  | Cmd + Z |
| Redo | Ctrl + Shift + Z  | Cmd + Shift + Z |

After undo, a snackbar shows **"Previous version restored"**. After redo, it shows **"Change restored"**. If there is nothing to undo or redo, nothing happens and no message is shown.

## What can be undone

- Adding, editing, and completing a todo
- Completing a **recurring todo** counts as **one** step, even though it creates a new todo
- Deleting a todo
- Renaming or removing an attribute value across all todos (see [renaming and removing attributes](https://github.com/ransome1/sleek/wiki/Renaming-and-removing-attributes))

## What cannot be undone

- Archiving completed todos
- Moving a todo to another file

After one of these, the next change starts a new history. Older steps are no longer available.

## When the shortcut is ignored

- While the todo dialog, a prompt, the settings, or any open picker or popup is open
- While a text field has focus. The text field keeps its own undo and redo
- When you hold the key down and it repeats

## How the history works

- The history is kept in memory only. It is lost when you close sleek
- The history belongs to the active file. When you switch to a different file and change something there, the history is cleared
- If a file is changed outside sleek, for example by a sync tool or another editor, the history is cleared. This makes sure undo never overwrites those outside changes

## Settings

The number of steps is set with the `undoHistoryLimit` key in [sleek's config file](https://github.com/ransome1/sleek/wiki/User-data-folder-location). It is not in the user interface.

- **Default**: `10` steps for undo, and `10` for redo
- **`0`**: turns undo and redo off

See [settings](https://github.com/ransome1/sleek/wiki/Settings) for all other options.
