This page walks through some of the features of the OpenDXL Environment Console's Terminal.

[ ![](images/terminal.png)](images/terminal.png)

The terminal allows access to a **`bash`** shell for the purpose of executing commands and managing files within the OpenDXL environment.

### Root OpenDXL Directory

The directory **`/opendxl`** maps to the **`VOLUME`** location that was specified when the container was created (see [Configure Volume](Graphical-OpenDXL-Environment-Installation#configure-volume) for more details).

### Cut, Copy and Paste Operations

The following table details how to perform cut, copy, paste, and undo commands in the editor:

| Operating System | Cut | Copy | Paste | Undo |
|------------------|-----|------|-------|------|
| Windows | **`CTRL+X`**<br>&nbsp;&nbsp;&nbsp;&nbsp;or<br>**`SHIFT+DELETE`** | **`CTRL+C`**<br>&nbsp;&nbsp;&nbsp;&nbsp;or<br>**`CTRL+INSERT`** | **`CTRL+V`**<br>&nbsp;&nbsp;&nbsp;&nbsp;or<br>**`SHIFT+INSERT`** | **`CTRL+Z`** |
| Mac | **`COMMAND+X`**| **`COMMAND+C`** | **`COMMAND+V`** | **`COMMAND+Z`** |

### Context Menu

Right-clicking in the editor will display the following context menu. The context menu includes several editor operations including **`Save`** along with their associated keyboard shortcuts.

[[images/fileeditorcontextmenu.png]] 

> **NOTE**: Currently, the context menu's **`Cut`**, **`Copy`**, and **`Paste`** operations do not work reliably. It is recommended that the keyboard shortcuts listed above be used instead.
