All files are deleted upon completion, with the exception of the logs.

Baseline assets are installed in the following directory: `/usr/local/Baseline`

Within the Baseline folder are the following:
- `Packages/`
- `Scripts/`
- `Baseline.sh`

The installation package also installs and loads a LaunchDaemon: `/Library/LaunchDaemons/com.secondsonconsulting.baseline.plist`

Baseline logs can be found at `/var/log/Baseline.log`
The full `set -x ` verbose script output can be found at `/var/log/BaselineOutput.log`