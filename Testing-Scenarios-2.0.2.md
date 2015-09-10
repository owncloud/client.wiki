### Alternative WebDAV Url

We added a branding option called `webDavPath()` which can be set to a different path than remote.php/webdav in case customer installation have an alternative route. See https://github.com/owncloud/enterprise/issues/481 for more details.

For testing, this has two flavours: 
1. Test that standard builds (normal nightlies) still work and can be configured properly.
2. Builds with a branded WebDAV path. For this, a special server setup is needed that responds to the alternative route. Best approach is probably to include a partner with such a setup in the testing.