The GUI consists mainly of the following elements:

* A system tray / menu bar icon with a main menu.
* A submenu showing recently changed files (clicking on a file will reveal it in the default file manager).
* A settings pane.
* A window to view sync issues.

When the GUI detects an already running daemon, it will attach itself to the daemon. In this case, quitting the GUI will leave the daemon running (the menu entry will read "Quit Maestral GUI"). Otherwise, the GUI will create a new daemon on startup and kill it on shutdown (the menu entry will read "Quit Maestral").

The "Start on login" option for the GUI is currently supported on macOS and on Linux desktops which follow the XDG autostart specification (such as Gnome and KDE Plasma). This does not include the Raspbian desktop.

![macOS GUI](https://github.com/SamSchott/maestral-dropbox/blob/develop/screenshots/macOS_dark.png)
