## Basic

* Mac OS X or Linux 2.6+
* Python 3.6 or higher

Maestral may also run on other platforms (apart from Windows). If you manage to run Maestral on BSD Unix, please let me know.

## GUI

The GUI is written entirely in PyQt5 and will require PyQt 5.9 or higher. For a consistent user interface and dark-mode support on macOS, you will need PyQt5 5.12 or higher.

Since the GUI is a system tray / menu bar app, it does require a desktop environment with a system tray. This is no longer the case in Gnome 2.6+, although Ubuntu ships with its own system tray extension. For Gnome desktop environments that do not provide a system tray, I recommend installing [gnome-shell-extension-appindicator](https://github.com/ubuntu/gnome-shell-extension-appindicator).

The GUI is regularly tested on the platforms which I use:

* macOS Mojave
* Ubuntu 18.04 LTS “Bionic Beaver”
* CentOS 6
* Fedora 29

## App Bundle

The application bundle, available from the [Releases](https://github.com/SamSchott/maestral-dropbox/releases) tab for macOS High Sierra and higher, comes with all requirements bundled. There is no need for any additional installations.
