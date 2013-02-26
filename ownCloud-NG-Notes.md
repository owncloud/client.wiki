# Startup

The application startup needs to perform the following steps to confirm correct access to the owncloud server:

1. GET to status.php - ensures the network connection to the server, not authenticated. Delivers version of the server. Performs SSL verification.
2. Credential Fetch - Gets credentials from the credential store. Asynchronous step.
3. Credential check, perform a GET on ownCloud root (/) - needs proper credentials.

This functionality should be moved to a class called connection validator. It can be used multiple: on initial setup, on settings saving and on application startup.
