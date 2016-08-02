Obviously, older feature should be tested too: [https://github.com/owncloud/client/wiki/Testing-Scenarios]

## Application Password

Check that for server >= 9.1, the login dialog and the wizard (everywhere a password is needed) show a link to get an app password. And this link should work and point to the location to create the app password. No matter if we were loged in or not in the browser already.

## Share Dialog

Check the mail link button (issue #3261 )

## Backup restore

When the data-finger print is changed, all the files thaty were changed are backup'ed in a conflict file
