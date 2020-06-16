## Overview

You can get an overview of all available commands by running `maestral -h` or `maestral --help` in the command line:

```
Usage: maestral [OPTIONS] COMMAND [ARGS]...

  Maestral Dropbox client for Linux and macOS.

Options:
  -h, --help  Show this message and exit.

Commands:
  gui            Runs Maestral with a GUI.
  start          Starts the Maestral daemon.
  stop           Stops the Maestral daemon.
  restart        Restarts the Maestral daemon.
  autostart      Automatically start the maestral daemon on log-in.
  pause          Pauses syncing.
  resume         Resumes syncing.
  status         Returns the current status of the Maestral daemon.
  file-status    Returns the current sync status of a given file or folder.
  activity       Live view of all items being synced.
  ls             Lists contents of a Dropbox directory.
  link           Links Maestral with your Dropbox account.
  unlink         Unlinks your Dropbox account.
  move-dir       Change the location of your local Dropbox folder.
  excluded       View and manage excluded folders.
  rebuild-index  Rebuilds Maestral's index.
  revs           Lists old revisions of a file.
  restore        Restores an old revision of a file to the given path.
  configs        Lists all configured Dropbox accounts.
  notify         Manage Desktop notifications.
  log            View and manage Maestral's log.
  analytics      Enables or disables sharing of error reports.
  account-info   Shows your Dropbox account information.
  about          Returns the version number and other information.
```

Help on a specific command is available through `maestral COMMAND --help` and will list allowed arguments and options.

Some commands will always work, e.g., `maestral move-dir` and `maestral unlink`, but some require a running daemon, e.g., `maestral activity`, `maestral status`, `maestral pause/resume`, etc. If such a command is invoked without a daemon running, it will return with an error message.

When a command shows paths relative to your Dropbox folder in its output, those paths may be in lower case. This is because Dropbox itself is case-insensitive and Maestral internally converts Dropbox paths to lower case. Formatting of path output may change in the future.

## Command groups

Of the above commands, `excluded`, `notify` and `log` are "command groups" which bundle sub-commands specific to a certain functionality.

The `excluded` command group can be used to view and manage excluded files and folders:

```
add     Adds an item to the excluded list and re-syncs.
list    Lists all excluded items.
remove  Removes an item from the excluded list and re-syncs.
```

The `notify` command group can be used to view and manage desktop notification settings:

```
level   Gets or sets the level for desktop notifications.
snooze  Snoozes desktop notifications of file changes for a given number of minutes.
```

The `log` command group provides an interface to manage Maestral's log output:

```
clear  Clears Maestral's log file.
level  Gets or sets the log level.
show   Prints Maestral's logs to the console.
```

Changes to the log level will immediately affect a running Maestral instance. This functionality is currently only available through the CLI.

## file-status

The `maestral file-status` command takes an absolute path to a local file as input and returns its sync status. The return value will be either `unwatched`, `uploading`, `downloading`, `error` or `up to date`. If syncing is paused or Maestral is not running, this command will always return `unwatched`. This command can be used to write a plugin which shows the sync status as overlay icons in a file manager.