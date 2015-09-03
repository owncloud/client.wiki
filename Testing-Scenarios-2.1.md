### [Login notifications](https://github.com/owncloud/client/issues/3350)
* The flow of when a login window was changed, so it would be nice to verify that we don't either:
  Enter an infinite loop of showing notifications since a login window is expected to end the loop (but would not happen in some cases)
  Or that a login window should be shown, but that a "can't login" notification is shown instead (for example if a Sign In button is pressed).
* A notification should be shown if the login credentials have been invalidated by the server, or at startup
* A login window should be shown if the user explicitly request to login, either through the new Sign In button in the account settings, either through the tray icon.

### [Sharing with ownCloud Users and Groups](https://github.com/owncloud/client/issues/3737)

### [Faster local discovery phase](https://github.com/owncloud/client/issues/2297)

Acceptance criteria: Local repository discovery does not take noticeable time any more. Uploads of new files start immediately.

### [Fetch Configurations from Server](https://github.com/owncloud/client/issues/1597)

### [New Activity View](https://github.com/owncloud/client/issues/3728)
