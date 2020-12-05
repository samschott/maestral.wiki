## Overview

You can get an overview of all available commands by running `maestral -h` or `maestral --help` in the command line:

```
Usage: maestral [OPTIONS] COMMAND [ARGS]...

  Dropbox client for Linux and macOS.

Options:
  -V, --version  Show version and exit.
  -h, --help     Show this message and exit.

Core Commands:
  start          Start the sync daemon.
  stop           Stop the sync daemon.
  restart        Restart the sync daemon.
  gui            Run the GUI if installed.
  pause          Pause syncing.
  resume         Resume syncing.
  link           Link with a Dropbox account.
  unlink         Unlinks your Dropbox account.

Information:
  status         Show the status of the daemon.
  file-status    Show the sync status of a local file or folder.
  activity       Live view of all items being synced.
  history        Show recently changed or added files.
  ls             List contents of a Dropbox directory.
  account-info   Show linked Dropbox account information.
  configs        List all configured Dropbox accounts.
  about          Return the version number and other information.

Settings:
  autostart      Automatically start the sync daemon on login.
  excluded       View and manage excluded folders.
  notify         Manage desktop notifications.
  analytics      Enable or disables sharing of error reports.

Maintenance:
  move-dir       Move the local Dropbox folder.
  rebuild-index  Rebuild the sync index.
  restore        Restore a previous version of a file.
  log            View and manage the log.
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