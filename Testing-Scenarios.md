Add _manual_ test here that are
* critical for the applications basic functionality
* features that might easily regress, esp. bugs that you have fixed (add bug number)

# Installer/Uninstaller

# Network-related
* Network goes away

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
