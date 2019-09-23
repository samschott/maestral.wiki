By default, Maestral will follow symlinks, even if they point to locations outside of your Dropbox folder. It will raise a sync issue in case of broken symlinks.

However, it is not recommended to use symlinks in your Dropbox folder, either with the official client or Maestral. Depending on your platform, you may experience slow indexing and high CPU usage with symlinks, or the linked items may only be synced when restarting Maestral or pausing and resuming sync. Under certain circumstances, the symlink may be silently replaced by the actual item it points to.

In a future version, Maestral may no longer follow symlinks but sync them as actual files instead. This change will be announced in the release notes. 