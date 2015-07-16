### Multi accounts  [https://github.com/owncloud/client/issues/3084]
* The config (account and folders) from the previous version should be kept when upgrading
* One can now configure several accounts by pressing on the new account button in the general settings
* accounts can be deleted
* the accounts show up in the owncloud tray icon menu and the actions there work correctly
* the overall tray icon status correctly adjusts as folders and accounts change state
* one can add and remove folders per account and the changes persist correctly when the client restarts
* the password dialog contains the account and user name

### Selective sync new UI
* The selective sync is now in the main account page in the config.
* One can expand a folder to see the selective sync 
* The size of each folder should be there
* When one folder is expended there should be a message explaining selective sync
* Selective sync should work as before

### Confirm feature [https://github.com/owncloud/client/issues/3148]
* Shared folder of more than 100M are not sync'ed by default
* when there is a new shared folder of more than 100M, one get a notification in the account settings.
* The selective sync items of such folder are red and disabled by default until confirmed

### Long Pathnames in Windows [https://github.com/owncloud/client/issues/60]
* on Windows, now long Pathnames that are longer than 260 bytes can be used. 
* To test, create deep pathes and put files in, let sync. Verify that all operations like adding, editing, removing, renaming of files works in deep directories and all is propagated nicely to the server.


