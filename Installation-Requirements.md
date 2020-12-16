## Basic

* Mac OS X Mojave or higher or Linux 2.6 or higher
* Python 3.6 or higher

Maestral may also run on other platforms (apart from Windows). If you manage to run Maestral on BSD Unix, please let me know.

## GUI

The GUI is provided by separate packages `maestral-qt` for Linux and `maestral-cocoa` for macOS. The Linux GUI requires PyQt 5.9 or higher. While the GUI will run with Qt 5.9, support of some platform features such as high-dpi scaling will be limited. Qt 5.12 or higher is recommended for newer platforms.


To install the GUI, you can either specify the gui extra when install Maestral

```
$ python3 -m pip install --upgrade maestral[gui]
```

or directly pip-install `maestral-qt` / `maestral-cocoa `.

Since the GUI is a system tray / menu bar app, it does require a desktop environment with a system tray. This is no longer the case in Gnome 2.6+, although Ubuntu ships with its own system tray extension. For Gnome desktop environments that do not provide a system tray, the [gnome-shell-extension-appindicator](https://github.com/ubuntu/gnome-shell-extension-appindicator) is recommended.

The GUI is regularly tested on the platforms which I have access to:

* macOS 10.14 Mojave and macOS 11 Big Sur
* Ubuntu 20.04
* CentOS 6
* Raspbian on Raspberry Pi 3B+

## systemd journal support

Logging to the systemd journal requires [python-systemd](https://github.com/systemd/python-systemd) which is currently not a dependency but will be installed when specifying the 'syslog' extra in the installation command:
```
$ python3 -m pip install --upgrade maestral[syslog]
```
Note however that a pip installation will build python-systemd from source and requires gcc, systemd headers and python headers and may therefore fail on some systems. It is recommended to install python-systemd from your distribution's package manager instead:

On Fedora/RHEL/CentOS:
```
dnf install python3-systemd
```
On Debian/Ubuntu/Mint:
```
apt-get install python3-systemd
```

## App bundle

The application bundle, available from the [Releases](https://github.com/SamSchott/maestral-dropbox/releases) tab for macOS High Sierra and higher, comes with all requirements bundled. There is no need for any additional installations.

## Notes on Raspberry Pi

Maestral has been shown to run on Raspberry Pi but requires at least Python 3.6 while, as of this writing, Raspbian comes preinstalled with versions 2.7 and 3.5. You will therefore need to build Python 3.6 yourself. Build instructions can be found for example [here](https://medium.com/@isma3il/install-python-3-6-or-3-7-and-pip-on-raspberry-pi-85e657aadb1e).

If you would like to use the GUI, you will also need to build PyQt5 since (for the time being) there is no pre-built wheel for arm64. Due to the low amount of memory on a Pi 3, the build will fail unless you temporary disable the Desktop GUI. To do that, run `sudo raspi-config`, select `Boot Options`, `Desktop/CLI` and then choose the second option. After rebooting the system, you should have enough memory to build `PyQt5`. So just run
```
python3.6 -m pip install --upgrade maestral[gui]
```

Building `PyQt5` may take _a couple of hours_. If the build keeps failing for low memory, you might need to temporary stop some services running in the background (like webserver, squid, etc).
After everything is finished successfully, run the `raspi-config` again, reboot and enjoy your Maestral installation!

Currently, the "Start on login" option of the GUI does not support the Raspbian Desktop. If you want the GUI to run on startup, first make an executable sh file containing `maestral gui`. Then edit `/home/pi/.config/lxsession/LXDE-pi/autostart` and add to a new line @ followed by the sh file path.