## Basic

* Mac OS X or Linux 2.6+
* Python 3.6 or higher

Maestral may also run on other platforms (apart from Windows). If you manage to run Maestral on BSD Unix, please let me know.

## GUI

The GUI is provided a separate package `maestral-qt` and a native Cocoa GUI for macOS is in development (`maestral-cocoa`). The current GUI requires PyQt 5.9 or higher. While the GUI will run with Qt 5.9, support of some platform features such as high-dpi scaling will be limited. Qt 5.12 or higher is recommended for newer platforms.


To install the GUI, you can either specify the gui extra when install Maestral

```
$ python3 -m pip install --upgrade maestral[gui]
```

or directly pip-install `maestral-qt`.

Since the GUI is a system tray / menu bar app, it does require a desktop environment with a system tray. This is no longer the case in Gnome 2.6+, although Ubuntu ships with its own system tray extension. For Gnome desktop environments that do not provide a system tray, the [gnome-shell-extension-appindicator](https://github.com/ubuntu/gnome-shell-extension-appindicator) is recommended.

The GUI is regularly tested on the platforms which I have access to:

* macOS Catalina
* Ubuntu 18.04 LTS “Bionic Beaver”
* CentOS
* Fedora
* Raspbian on Raspberry Pi 3B+

## GUI on Raspberry Pi
Raspberry Pi has a special installation procedure. This is tested on Raspberry Pi 3B+

First of all you have to install Python 3.6. Raspbian does not come with pre-built Python 3.6 binaries so you have to build it yourself. Here is how you can do it:
```
sudo apt-get install -y build-essential tk-dev libncurses5-dev libncursesw5-dev libreadline6-dev libdb5.3-dev libgdbm-dev libsqlite3-dev libssl-dev libbz2-dev libexpat1-dev liblzma-dev zlib1g-dev libffi-dev qt5-default pyqt5-dev pyqt5-dev-tools
wget https://www.python.org/ftp/python/3.6.8/Python-3.6.8.tgz
sudo tar zxf Python-3.6.8.tgz
cd Python-3.6.8
./configure
make -j 4
make altinstall
```

Then, you have to add new Python's binaries path to the $PATH. To do that you have to edit `~/.profile` and add this line:
```
export PATH="$PATH:/home/pi/.local/bin"
```

Now Maestral is ready to be installed (well, kind of). _If you have a Raspberry Pi 4 fell free to skip this._ While installing Maestral, a dependency called `PyQt5` is needed, and (for the time being) there is no pre-built wheel for arm64 so it has to be built. But due to the low amount of memory Raspberry Pi has, the build fails. So what you have to do is temporary disable the Desktop GUI. To do that, run `sudo raspi-config`, select `Boot Options`, `Desktop/CLI` and then choose the second option. After rebooting the system, you should have enough memory to build `PyQt5`. So just run
```
python3.6 -m pip install --upgrade maestral[gui]
```

Building `PyQt5` should take _a couple of hours_ so feel free let it run and do something else in the meantime. If the build keeps failing for low memory, you might need to temporary stop some services running in the background (like webserver, squid, etc).
After everything is finished successfully, run the `raspi-config` again and change the GUI option back to the last one (or the 3rd if you don't want it to autologin). Reboot and enjoy your Maestral installation!

If you want it to run on startup, first make an executable sh file containing `maestral gui`. Then edit `/home/pi/.config/lxsession/LXDE-pi/autostart` and add to a new line @ followed by the sh file path.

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
