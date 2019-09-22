<img src="https://raw.githubusercontent.com/SamSchott/maestral-dropbox/master/maestral/gui/resources/Maestral.png" align="right" title="Maestral" width="110" height="110"> Welcome to the Maestral wiki! These pages provide support for and answer common questions about Maestral. You can you use the table of content on the right to navigate this wiki

## About

Maestral is an open-source Dropbox client written in Python. The project's main goal is to provide a client for platforms and file systems that are no longer directly supported by Dropbox. This was motivated by Dropbox temporarily dropping support for many Linux file systems but can also be used on systems that no longer meet Dropbox's minimum requirement of glibc < 2.19, such as CentOS 6. 

Currently, Maestral does not support Dropbox Paper, the management of Dropbox teams and the management of shared folder settings. If you need any of this functionality, please use the Dropbox website or the official client. As of version 0.3.0, Maestral does support the syncing of multiple Dropbox accounts.

The focus on "simple" file syncing does come with advantages: the Maestral App on macOS is 80% smaller than the official Dropbox app (50 MB vs 290 MB) and uses 70% less memory. The app size and memory footprint can be more than halved when installing and running Maestral without a GUI.

Finally, since Maestral is not an official Dropbox client but just a connected application, it will not count towards the three devices limit for basic Dropbox accounts.

## Installation

A binary is provided for macOS High Sierra and higher and can be downloaded from the Releases tab. On other platforms, download and install the Python package from PyPI:
```console
$ python3 -m pip install --upgrade maestral
```
You can also install the latest beta:
```console
$ python3 -m pip install --upgrade --pre maestral
```
``pip`` will automatically install all dependencies that are required to run Maestral form the command line. If you intend to use the graphical user interface, you also need to install PyQt5, either from PyPI or from your platforms package manager.

Maestral also facilitates integration with systemd, by notifying systemd when it has been successfully started or is about to shut down, by sending status notifications to systemd and by logging to its journal. This support requires additional python packages ``systemd-python`` and ``sdnotify``. They will be automatically installed when specifying the 'systemd' extra in the installation command
```console
$ python3 -m pip install --upgrade maestral[systemd]
```
but ``systemd-python`` may require additional system packages to function properly. Please refer to its documentation for full installation instructions

## Getting started

To run Maestral with a GUI, open the installed app on macOS or run ``maestral gui`` in your system console. Maestral will then guide you through linking your Dropbox account, setting up the location of your local Dropbox folder and choosing which folders to sync locally. It will then live in your system tray, where you can access its menu to pause and resume syncing, change settings and view all recently changed files.

To start Maestral as a command line app, run ``maestral start``. You will be guided through the same setup, but through command line dialogs. When finished, Maestral will keep running in the background as a daemon. You can pause and resume syncing by running ``maestral pause`` and ``maestral resume`` and change sync settings through various commands. To view all available commands, run ``maestral --help``.

Finally, you can always attach a GUI to a running Maestral daemon by running ``maestral gui`` from the command line.