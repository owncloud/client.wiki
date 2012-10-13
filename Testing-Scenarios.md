# Introduction

Add _manual_ test here that are
* critical for the applications basic functionality
* features that might easily regress, esp. bugs that you have fixed (add bug number)

Use this as a guide to test releases in the beta phase. All tests should be described in a way such that they can be performed by anyone (no hard developer knowledge should be required). It is strongly recommended never to test with production data. always use at least a test-user. These tests are designed to make the Client explode or at least push it to its limits. You have been warned!

## Where to find directories on the various OSes

<table>
<tr><th></th><th>Windows</th><th>Mac OS X</th><th>Linux</th></tr>
<tr>
  <td>User app settings</td>
  <td><tt>%LOCALAPPDATA%\ownCloud</tt></td>
  <td><tt>~/Library/Application Support/ownCloud</tt></td>
  <td><tt>~/.local/share/data/ownCloud</tt></td>
</tr>
<tr>
  <td>System-wide app directory</td>
  <td><tt>%ProgramFiles(x86)%\ownCloud</tt></td>
  <td><tt>/Applications/ownCloud.app/Contents/Resources</tt></td>
  <td><tt>/usr/bin (binary)</tt><br /><tt>/etc/owncloud (settings)</tt></td>
</tr>
<tr>
  <td>Default sync directory</td>
  <td><tt>%USERPROFILE\ownCloud</tt></td>
  <td><tt>~/ownCloud</tt></td>
  <td><tt>~/ownCloud</tt></td>
</tr>
</table>

# Test classes

## Installer/Uninstaller
* Install ownCloud
 * expected: files to be found in System-wide app directory.

## Setup
* Check if hostnames are accepted correctly by the input field
* Check if self-signed certificates are being accepted

## Syncing
* User stopps syncing
 * Expected: Client stops syncing
 * Error: Client crashes, Client stays in sync state (check with --logwindow output!)

## Network-related
* Network goes away
 * Expected: Client recovers
 * Error: Client crashes, client stays in error state

## Crash Recovery
* client crashes (kill -9, force end via task manager)
 * Expected: client recovers
 * Error: client shows error message, DB corrupts, settings are forgotten
 * Important: check behavior also with clean settings directory. Does the client forget its credentials?

## Server interaction checks
* Client must not initiate new session per request, make sure cookie gets passed along.
* Remove DB.
 * Expected results: no changes after initial sync.
 * Tolerated: some conflicts when server and client are not time-synced
 * Error: Conflict files get uploaded to server

## Upgrade (where applicable)
* Upgrade from previous client version (server stays the same)
* Upgrade from previous server version (client stays the same)
* Upgrade server and client