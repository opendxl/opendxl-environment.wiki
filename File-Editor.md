This page walks through some of the features of the OpenDXL Environment Console's File Editor.

[ ![](images/fileeditor.png)](images/fileeditor.png)

The following table details how to perform cut, copy, paste, and undo commands in the editor:

| Operating System | Cut | Copy | Paste | Undo |
|------------------|-----|------|-------|------|
| Windows | **`CTRL+X`**<br>&nbsp;&nbsp;&nbsp;&nbsp;or<br>**`SHIFT+DELETE`** | **`CTRL+C`**<br>&nbsp;&nbsp;&nbsp;&nbsp;or<br>**`CTRL+INSERT`** | **`CTRL+V`**<br>&nbsp;&nbsp;&nbsp;&nbsp;or<br>**`SHIFT+INSERT`** | **`CTRL+Z`** |

As highlighted in the screen shot above, the `opendxl` directory that was created during the installation process is mapped to `/opendxl` within the container.

Clicking on individual rows in the file manager will select them, while double clicking on a directory will descend into it, displaying its contents.

> Multiple selection is also supported in the file manager.<br><br>
> **`SHIFT`** can be used to select a consecutive set of files and folders. <br>
> **`CONTROL`** on Windows and **`COMMAND`** on Mac can be used to select multiple files anywhere in the file list (not necessarily next to each other).

The following table describes the action buttons that reside across the bottom of the file manager interface:


|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Button&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Name|Description|
|------|----|-----------|
|[[images/helpbutton.png]]| Help | Displays the Cloud Commander Help page. |
| [[images/renamebutton.png]] | Rename | Displays a dialog that allows for the last selected file/folder to be renamed. |
| [[images/viewbutton.png]] | View | Displays viewer with the contents of the last selected file/folder. If the selected item is a folder, details about its contents are displayed. |
| [[images/editbutton.png]] | Edit | Displays editor with the contents of the last selected file/folder. If the selected item is a folder, details about its contents are displayed.<br><br>See the [File Editor page](File-Editor) for detailed information regarding the file editor. |
| [[images/newdirectorybutton.png]] | New Directory | Displays a dialog prompt used to create a new directory.  |
| [[images/deletebutton.png]] | Delete | Deletes the currently selected files/folders. |
| [[images/menubutton.png]] | Menu | Displays a context-sensitive pop-up menu for the selected files/folders.<br><br>See [Context Menu](#context-menu) for more information. |
| [[images/settingsbutton.png]] | Settings | Displays the Cloud Commander settings dialog. |
| [[images/terminalbutton.png]] | Terminal | Opens the command line terminal.<br><br>See the [Terminal page](Terminal) for detailed information regarding the terminal. | |

### Context Menu

The context menu displays actions that can be performed on the selected files/folders. Some of these actions duplicate functionality already available via the buttons on the bottom of the interface (view, edit, delete, etc.) while others are unique to this menu (cut, copy, paste, etc.).

[[images/contextmenu.png]] 