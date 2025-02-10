...but it's just like a memo, like a reminder.

## Important
### License
- **All changes contributed to the AviUtl Installer Script will be released under the [MIT License](https://github.com/menndouyukkuri/aviutl-installer-script/blob/main/LICENSE).\
If you do not agree, do not create pull requests.**

## Note
* **When using `Start-Process`, you must always specify `-WorkingDirectory`, even when executing in the current directory.\**
**This is a countermeasure for [#13](https://github.com/menndouyukkuri/aviutl-installer-script/issues/13#issuecomment-2646156370). You can specify the current directory with `-WorkingDirectory (Get-Location).Path`.**
* When handling Japanese characters in Windows PowerShell (5.x) with the default Japanese setting, the character encoding needs to be set to Shift JIS.\
Be careful as editing on GitHub will overwrite it with UTF-8. Also, please check your editor's settings.
* **The character encoding for aviutl.ini and exedit.ini needs to be set to Shift JIS**.\
Be careful as editing on GitHub will overwrite it with UTF-8. Also, please check your editor's settings.
* On the screen display, the term "folder" is used, while "directory" is used in other places.\
The reason for using "folder" in the screen display, despite it being a command line, is to make it easier for general users to understand the display.