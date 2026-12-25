# GitKraken Deletion

A short guide to completely removing **GitKraken** from a Windows PC by deleting
the folders it leaves behind in your user profile.

## Overview

Uninstalling GitKraken through Windows does not always remove its user data.
This repository documents where those leftover folders live and how to delete
them so a clean reinstall starts fresh.

## Steps

1. Open File Explorer and go to:

   ```
   C:\Users\<my_username>\AppData\Roaming
   ```

   > Tip: replace `<my_username>` with your Windows username, or paste
   > `%APPDATA%` into the File Explorer address bar to jump straight there.

2. Locate the `.gitkraken` and `GitKraken` folders.
3. Delete both folders.

If you have not uninstalled the application yet, do that first via
**Settings > Apps > Installed apps > GitKraken > Uninstall**, then run the steps
above to remove the remaining data.

## Notes

- **This permanently deletes your GitKraken settings, profiles, and local app
  data.** Back up anything you need before deleting.
- Deleting these folders does not affect your Git repositories themselves.
- The original guide is also available in
  [`How to delete gitkraken completely.txt`](./How%20to%20delete%20gitkraken%20completely.txt).

## Contributing

Issues and pull requests with corrections or additional cleanup locations
(e.g. for macOS or Linux) are welcome.
