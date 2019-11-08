Maestral currently supports the syncing of multiple Dropbox accounts by running multiple instances. This needs to be configured from the command line. For example, before running `maestral gui`, one can set up a new configuration with `maestral config new`. The configuration name should then be given as command line option `--config-name` before running maestral. For example:

```shell
$ maestral config add "personal"
$ maestral config add "work"
$ maestral gui --config-name="personal"
$ maestral gui --config-name="work"
```
This will start two instances of Maestral, syncing a private and a work account, respectively. All Maestral commands, apart from `maestral about` and the `maestral config` commands themselves, accept the `--config-name` option.

By default, the Dropbox folder names will contain the capitalised config-name in braces. In the above case, this will be "Dropbox (Personal)" and "Dropbox (Work)".

You can list all existing configurations with `maestral config list` and delete an existing configuration with `maestral config delete`. Note that your local files will not be deleted when removing a configuration.