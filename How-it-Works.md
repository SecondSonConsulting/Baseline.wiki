When the Baseline installation package is run, assets are delivered as well as a LaunchDaemon. The LaunchDaemon calls the primary script `/usr/local/Baseline/Baseline.sh`. This method is used in order to ensure your management tools are not paused waiting for Baseline to complete. 

## Order of Operations

Once the primary script is run, the following sequence occurs:
1. Verifies a configuration file in the preference doman of `com.secondsonconsulting.baseline` is present on the device.
    1. Baseline will timeout after 10 minutes if a profile cannot be found.
1. If Installomator labels are defined in the mobile configuration profile, then the latest version of Installomator is downloaded and installed.
1. The latest version of SwiftDialog is installed.
    1. This will be downloaded from Github, unless you bundle your own version and place it in `/usr/local/Baseline/Packages/SwiftDialog.pkg` 
1. Baseline then waits until an active end user is logged in on the device.
    1. This process does not have a timeout and will continue to wait until a user has logged in.
1. When a valid user is identified `InitialScripts` are processed.
    1. There is no SwiftDialog component to `InitialScripts`. This is where you can customize your welcome experience to suit your use case by writing your own SwiftDialog script and calling it here.
1. Once `InitialScripts` are completed, a SwiftDialog progress list will show each additional item as it is processed.
1. Installomator is used to process any labels defined in the configuration profile
2. Any packages defined inthe configuration profile are run.
3. Any scripts defined in the configuration profile are run.
4. If a custom app icon has been configured for SwiftDialog, then it will be reinstalled in order to pickup this icon.
5. Baseline deletes the LaunchDaemon, so that it is not loaded again after a restart.
6. The entire directory `/usr/local/Baseline` is deleted.
7. The user is presented with a simple message indicating whether everything went smoothly or if there were errors. This message has a timer.
8. After the timer the device forcibly restarts via `shutdown -r now`.
    1. This restart can optionally be disabled with a profile key.

## Additional Info

Baseline uses the `--blurscreen` SwiftDialog feature to prevent user access during the setup process. There is an optional "escape" key to close the Dialog windows using `CMD+]`. Using this escape key does not stop Baseline from running, it only closes the Dialog window. 
