All files are deleted upon completion, with the exception of the logs.

Baseline assets are installed in the following directory: `/usr/local/Baseline`

Within the Baseline folder are the following:
- `Packages/`
- `Scripts/`
- `Icons/`
- `Baseline.sh`

The installation package also installs and loads a LaunchDaemon: `/Library/LaunchDaemons/com.secondsonconsulting.baseline.plist`

## Logs
Baseline outputs 3 possible log files:
- `/var/log/Baseline.log` : This file contains a manifest of each step that Baseline processed. This is the best place to find an overview of "What did Baseline do, and was it successful?"
- `/var/log/BaselineOutput.log` : Baseline runs with `/bin/zsh -x` or `set -x` which is a verbose shell mode that prints output containing all variable expansion and details of every single step along the way.
     * When run via the provided pkg, the included LaunchDaemon directs this verbose output here. 
     * When run manually in Terminal, the verbose output is sent to the standard output.
     * If running the script from a management tool, consider commenting out line 2 `set -x` to prevent a ton of data from being sent back to your tool.
- `/var/log/Baseline-ScriptsOutput.log` : For any `Scripts` or `InitialScripts` you have defined in your configuration file, the output of those scripts will be sent to this file. 
