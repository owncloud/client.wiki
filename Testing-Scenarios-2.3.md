Obviously, older feature should be tested too: [https://github.com/owncloud/client/wiki/Testing-Scenarios]

## Application Password

Check that for server >= 9.1, the login dialog and the wizard (everywhere a password is needed) show a link to get an app password. And this link should work and point to the location to create the app password. No matter if we were logged in or not in the browser already.

## Share Dialog

Check the mail link button (issue #3261 )

## Backup restore

When the data-finger print is changed, all the files thaty were changed are backup'ed in a conflict file

## External Storage Exclusion

https://github.com/owncloud/client/pull/5340

## Sync same local folder with multiple servers

https://github.com/owncloud/client/issues/3764

## Conflict files: use timestamp in filenames 

https://github.com/owncloud/client/issues/5273

## Do not blacklist 507 `InsufficientStorage`

https://github.com/owncloud/client/issues/5346

## New actions

### `Sync now`

https://github.com/owncloud/client/issues/2158

### `New account...`

https://github.com/owncloud/client/issues/5307

## New WebDAV endpoint 

- https://github.com/owncloud/client/issues/4007

## Sync scheduling

- https://github.com/owncloud/client/issues/5317
- https://github.com/owncloud/client/issues/5290
- https://github.com/owncloud/client/issues/5477

## Do not trigger syncs if files under hidden directories are modified

https://github.com/owncloud/client/issues/5163

## Shibboleth bugfixes

- https://github.com/owncloud/client/issues/5408
- https://github.com/owncloud/client/issues/5469

## HTTP Redirections 

https://github.com/owncloud/client/issues/2791 

## Remove all cookies when logging out

https://github.com/owncloud/client/pull/5383
