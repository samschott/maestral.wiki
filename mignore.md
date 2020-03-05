When excluding files or folders with selective sync (`maestral exclude` in the CLI), they will be removed from the local folder and kept in the cloud only. However, there also is a valid use case for excluding files from syncing which exist only in the local Dropbox directory and not in the cloud. Those could be for instance build artefacts or system files which Maestral does not already exclude by default. 

As of version 0.6.2 (currently in pre-release), Maestral supports excluding local files from syncing by using a ".mignore" file to specify patterns of file names to be ignored. The ".mignore" file must be saved in the top-level Dropbox folder. It uses the same syntax as [gitignore files](https://git-scm.com/docs/gitignore) and tries to adhere to the same paradigms:

- If you add a pattern to mignore, it will apply to new files and folder only. Items which are synced will continue syncing.
- If you remove a pattern from mignore, you will need to pause and resume syncing to index any newly included items. This will change in the future.
- If a local file or folder is move to an ignored path, it will be deleted from Dropbox.
- If an item is moved from an ignored path to an included one, it will be uploaded to Dropbox.
- When a file is excluded by mignore and a file with the same name is created in the cloud, the remote file will be downloaded and included in syncing. If the content differs from the local file content, a conflicting copy is created and both the copy and the original file will be included in syncing.

**Warning:** Currently, pattern matching is case sensitive. A pattern `Foo.txt` in mignore will match the file name "Foo.txt" but not "foo.txt". This may change in the stable version since Dropbox itself is case-insensitive. See the note about how Maestral handles [case-sensitive file systems](https://github.com/SamSchott/maestral-dropbox/wiki/Case-sensitive-file-systems). 


**Warning:** A long list of patterns in mignore may impact performance when Maestral is indexing a large number of file changes.