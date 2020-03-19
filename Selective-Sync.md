## Overview

With selective sync, you can select files and folders to remove from your hard drive but keep in your online account. Maestral will ask you during setup, before the initial download, which files or folder you would like to include in syncing. You can also select which items to sync later, through the GUI in the settings pane, or through the CLI with the `maestral excluded` command group. If you want to keep files or folder inside the Dropbox directory on your hard drive but not sync them to the cloud, you can use an [mignore](https://github.com/SamSchott/maestral-dropbox/wiki/mignore) file instead.

## Example CLI usage

To exclude a folder `Pictures` in your Dropbox from syncing, you can run:

```shell
$ maestral excluded add Pictures
```

To include the folder again, run:

```shell
$ maestral excluded remove Pictures
```

Items which have been excluded from syncing will be removed from your hard drive and items which have been newly included will be downloaded. The command `maestral excluded remove` will therefore only work when the sync daemon is running.

To list all currently excluded files and folders, run:

```shell
$ maestral excluded list
```

Finally, the command `maestral ls` will list all files and folders in your Dropbox or any of its directories together with the included state. For example:

```shell
$ maestral ls

folder  private  Manuscript          included            
folder  shared   Croatia Photos      included
folder  private  Python projects     excluded                     
folder  shared   Journey logs 2019   partially excluded
file    private  .mignore            included

```