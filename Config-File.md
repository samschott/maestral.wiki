The config files are located at `$XDG_CONFIG_HOME/maestral` on Linux and `~/Library/Application Support/maestral` on macOS. Each configuration will get its own INI file with the settings documented below.

You should never edit the config values manually but rather use the corresponding CLI commands or GUI options. This is for two reasons: First, a running instance of Maestral may overwrite manual changes to the config file at any time. Second, changes of some settings require Maestral to perform accompanying actions, e.g., download folders which have been removed from the excluded list or move the local Dropbox directory. Those will not be performed if you edit the file manually.

```ini
[main]

# The current Dropbox directory
path = /Users/samschott/Dropbox (Maestral)

# Default directory name for config
default_dir_name = Dropbox (Maestral)

 # List of excluded folders
excluded_folders = ['/test_folder', '/sub/folder'] 

# List of excluded files (currently not supported)
excluded_files = []

# Config file version (not the Maestral version!)
version = 11.0.0

[account]

# Unique Dropbox account ID. The account's email
# address may change and is therefore not stored here.
account_id = dbid:AABP7CC5bpYd8cGHqIColDFrMoc9SdhACA4

[app]

# Level for desktop notifications:
# 15 = FILECHAANGE
# 30 = SYNCISSUE
# 40 = ERROR
# 100 = NONE
notification_level = 15

# Level for log messages:
# 10 = DEBUG
# 20 = INFO
# 30 = WARNING
# 40 = ERR0R
log_level = 20

# Interval in sec to check for updates
update_notification_interval = 604800

# Enable or disable automatic error reports
analytics = True
```