Add _manual_ test here that are
* critical for the applications basic functionality
* features that might easily regress, esp. bugs that you have fixed (add bug number)

Use this as a guide to test releases in the beta phase. All tests can be performed by anyone. It is strongly recommended never to test with production data. always use at least a test-user. These tests are designed to make the Client explode or at least push it to its limits. You have been warned!

# Installer/Uninstaller

# Syncing
* User stopps syncing
 * Expected: Client stops syncing
 * Error: Client crashes, Client stays in sync state (check with --logwindow output!)

# Network-related
* Network goes away
 * Expected: Client recovers
 * Error: Client crashes, client stays in error state

# Crash Recovery
* client crashes (kill -9, force end via task manager)
 * Expected: client recovers
 * Error: client shows error message, DB corrupts, settings are forgotten
 * Important: check behavior also with clean settings directory. Does the client forget its credentials?

# Server-Interaction checks
* Client must not initiate new session per request, make sure cookie gets passed along.
* Remove DB.
 * Expected results: no changes after initial sync.
 * Tolerated: some conflicts when server and client are not time-synced
 * Error: Conflict files get uploaded to server

# Upgrade
