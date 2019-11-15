The main commands are:

```
Usage: maestral [OPTIONS] COMMAND [ARGS]...

  Maestral Dropbox Client for Linux and macOS.

Options:
  --help  Show this message and exit.

Commands:
  about          Returns the version number and other information.
  account-info   Prints your Dropbox account information.
  activity       Live view of all items being synced.
  config         Manage different Maestral configuration environments.
  errors         Lists all sync errors.
  excluded       View and manage excluded folders.
  file-status    Returns the current sync status of a given file or folder.
  gui            Runs Maestral with a GUI.
  link           Links Maestral with your Dropbox account.
  log            View and manage Maestral's log.
  ls             Lists contents of a Dropbox directory.
  notify         Enables or disables system notifications.
  pause          Pauses syncing.
  rebuild-index  Rebuilds Maestral's index. May take several minutes.
  restart        Restarts the Maestral daemon.
  resume         Resumes syncing.
  set-dir        Change the location of your Dropbox folder.
  start          Starts the Maestral as a daemon.
  status         Returns the current status of the Maestral daemon.
  stop           Stops the Maestral daemon.
  unlink         Unlinks your Dropbox account.
```

The `config` command group can be used to manage different Maestral configurations, for instance for separate Dropbox accounts:

```
Usage: maestral config [OPTIONS] COMMAND [ARGS]...

  Manage different Maestral configuration environments.

Options:
  --help  Show this message and exit.

Commands:
  add     Set up and activate a fresh Maestral configuration.
  list    List all Maestral configurations.
  remove  Remove a Maestral configuration.
```
More details are given in the [Multiple Dropbox Accounts](./Multiple-Dropbox-Accounts) page.

The `excluded` command group can be used to view and manage excluded folders:

```
Usage: maestral excluded [OPTIONS] COMMAND [ARGS]...

  View and manage excluded folders.

Options:
  --help  Show this message and exit.

Commands:
  add     Adds a folder to the excluded list and re-syncs.
  list    Lists all excluded folders.
  remove  Removes a folder from the excluded list and re-syncs.
```