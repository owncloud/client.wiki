# Desktop client next steps

Now that we got the big picture down and sketched out https://github.com/owncloud/mockups/blob/master/desktop/README.md, we need to decide how to split it up in small steps. What is feasible to do for the next release, how can we smoothly transition so it’s good for new users as well as existing ones, what do we prioritize?

I’m not sure about the order of anything except step 1 (and even all the points in there are not set in stone), but I ordered them according to the priority I would set.


## Step 1: simple sync & unify settings
 * The setup dialog will be like in the mockup, a simple input for server address, username and password. Default will simply sync the entire account (including Shared) to a local folder in the home directory called »ownCloud« or, depending on whitelabeling, another default folder **(Klaas, pretty far)**
 * The settings dialog will consolidate what is currently spread through »Configure« (server setting), »Status« (folder status and setting), »Add folder« (shortcut to what is available in Status), »Configure Proxy« and »About«. **(Danimo, started)**
 * In this iteration there will only be single account support (as already in the current version). Settings are just »use monochrome icons«, proxy settings and the credits – hence opening the settings dialog will by default have the account selected which is more relevant than proxy etc.
 * The single account view will show what server and user you are connected to, with ability to change the password. No storage usage indicator at this point. And below that a list of the mapped local–remote folders, in the first iteration very much like the current status dialog. Since simple sync is just a special case of the local–remote mapping being simply »server root«–»home/ownCloud«, the UI is the same. **(Danimo, working on it)**
 * Existing users will have all their mappings in this local–remote listing. New users will get the simple new setup dialog.
 * The tray icon menu should also reflect the new design, just listing
   * »Open local folder« (in case there are multiple folder connections just show one entry for each)
   * »Open ownCloud server«
   * in the future sync progress/state like »All files synced«, »Syncing 7 files«, »Offline (5 files unsynced)«
   * »Configure«
   * »Quit ownCloud«


## Step 2: sync & storage state
In the tray icon menu a line for sync progress/state like »All files synced«, »Syncing 7 files«, »Offline (5 files unsynced)« (like in the sketches).

Also a storage usage indicator in the account settings, showing a bar just like in Personal of the server.


## Step 3: file system indicators
A big problem at the moment is that knowing which files are synced and which aren’t requires you to open the status dialog and inquire there. Dropbox and others use sync status badges on files, so you can see the status directly in the file system.

For us this is especially important when people have their synced folders spread all over and not just in an ownCloud folder.

Danimo said this might be hard on OS X (should be outsourced) but easier on Windows and Linux. That would already be a good start.


## Step 4: context menu integration
Right-click menu on files inside a synced folder should have an »ownCloud« entry, containing:
 * Browse online (open ownCloud server with Files app at that location, go into preview mode if it’s a file)
 * Share link (public sharing)
 * Share file/folder (private sharing)

Right-click menu on any folder outside an already synced folder could contain an entry »Sync with ownCloud«, which leads to the settings and establishing a new local–remote sync pair.


## Step 5/6: selective sync from server
If you have a bunch of files on your server which you don’t necessarily want to sync down to every device (like all your music or videos on a netbook), there should be the option to not sync your entire account, but be able to deselect specific folders from the server to exclude them from being synced down to the client. (see Dropbox)


## Step 5/6: multiple accounts
The settings dialog is already designed to be able to handle multiple accounts. As soon as multiple account support is technically possible, there will be an »+ Add account« below the existing account entry. Additional accounts will just be listed below each other in the list, each acting as a quick status indicator as well as a way to switch to the detail view of that account.