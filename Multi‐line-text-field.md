When the multi-line text field is enabled, it allows for the `creation of todos with multiple lines`. However, this deviates from the standard todo.txt format, where each line in a text file corresponds to a single todo item. To accommodate this, the multi-line todo is consolidated into one line by replacing line breaks with a specific character – the `Data Link Escape` (DLE). This character is inserted by sleek into the text file and should remain invisible within sleek.

This

![Bildschirmfoto 2023-10-21 um 12 37 46 PM](https://github.com/ransome1/sleek/assets/11188741/ff138a95-5974-4656-b3f3-3af97949f5ca)

Will create this in the text file

![Bildschirmfoto 2023-10-21 um 12 38 45 PM](https://github.com/ransome1/sleek/assets/11188741/61fb63d4-bb5f-4453-9e91-33016a3eaddf)

While most other applications should handle this character without issue, there is a possibility that it could disrupt the functionality of some applications. Please keep this in mind.

## Bulk Todo Creation

When this setting is enabled, the multi-line text field can be used to create multiple todos simultaneously. Each line within the text field represents a distinct todo. If this setting is turned on, the number of todos to be created is displayed beside the Add/Update button in the todo dialog.

![Bildschirmfoto 2023-10-21 um 12 41 03 PM](https://github.com/ransome1/sleek/assets/11188741/db5f253e-9685-4d58-ae6c-c6b24c472980)