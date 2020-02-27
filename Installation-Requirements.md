## Basic

* Mac OS X or Linux 2.6+
* Python 3.6 or higher

Maestral may also run on other platforms (apart from Windows). If you manage to run Maestral on BSD Unix, please let me know.

## GUI

The GUI is provided a separate package `maestral-qt` and a native Cocoa GUI for macOS is in development (`maestral-cocoa`). The current GUI requires PyQt 5.9 or higher. For a consistent user interface and dark-mode support on macOS, you will need PyQt5 5.12 or higher.


To install the GUI, you can either specify the gui extra when install Maestral

```
$ python3 -m pip install --upgrade maestral[gui]
```

or directly pip-install `maestral-qt`.

Since the GUI is a system tray / menu bar app, it does require a desktop environment with a system tray. This is no longer the case in Gnome 2.6+, although Ubuntu ships with its own system tray extension. For Gnome desktop environments that do not provide a system tray, the [gnome-shell-extension-appindicator](https://github.com/ubuntu/gnome-shell-extension-appindicator) is recommended.

The GUI is regularly tested on the platforms which I have access to:

* macOS Mojave
* Ubuntu 18.04 LTS “Bionic Beaver”
* CentOS 6
* Fedora 29

## systemd integration

Maestral also facilitates integration with systemd, by notifying systemd when it has been successfully started or is about to shut down, by sending status notifications to systemd and by logging to its journal. Logging to the journal requires [python-systemd](https://github.com/systemd/python-systemd) which is currently not a dependency but will be installed when specifying the 'syslog' extra in the installation command:
```
$ python3 -m pip install --upgrade maestral[syslog]
```
However, `python-systemd` may require additional system packages to function properly and a simple pip-install may be insufficient. It is therefore recommended to install it through your distribution's package manager instead:

On Fedora/RHEL/CentOS
```
dnf install python-systemd python3-systemd
```
On Debian/Ubuntu/Mint
```
apt-get install python-systemd python3-systemd
```


## App bundle

The application bundle, available from the [Releases](https://github.com/SamSchott/maestral-dropbox/releases) tab for macOS High Sierra and higher, comes with all requirements bundled. There is no need for any additional installations.
