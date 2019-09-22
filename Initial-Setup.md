## Command line

When running Maestral from the command line for the first time, it will guide through the initial setup.

First, link your Dropbox account by following the provided link to retrieve your authorization token:
```
1. Go to: https://www.dropbox.com/oauth2/authorize? ...
2. Click "Allow" (you might have to log in first).
3. Copy the authorization token.
Enter the authorization token here:
```

Then, give a location for you local Dropbox folder. A default in your home directory will be provided:
```
Please give Dropbox folder location or press enter for default [~/Dropbox (Maestral)]:
```

Finally, select which top-level folders you would like to exclude form syncing:
```
Exclude '/Photos' from sync? [y/N]: N
Exclude '/Work documents' from sync? [y/N]: N
...
```

You can add lower-level folders manually later, by running ``maestral excluded add`` and see which folders are currently excluded with ``maestral excluded list``.

