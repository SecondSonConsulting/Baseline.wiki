## Configuring `Restart`
- By default, Baseline forces a restart on the device upon completion of all tasks. If you do not want this, you can add a boolean key of `Restart` and provide the value `false`
    
```
<key>Restart</key>
<false/>
```

- If this key is provided, the device is not forced to restart and the final dialog window will not include a timer.

## Configuring `ExitCondition`
- Define a file or folder path as a string.
- If this file or folder exists on the computer running Baseline, the script will exit quietly
- Use this if your deployment method lacks the ability to scope as needed, and prevent Baseline from running on computers you do not want it to run on.
- You can have one of your defined Scripts create a "completion file" and then use this key to have Baseline check for completion before proceeding.
- Do not escape whitespace with a `\`
- Do not quote your file path, even if there are spaces
- Avoid special characters
```
<key>ExitCondition</key>
<string>/Applications/Google Chrome.app</string>
```

## Configuring `CleanupAfterUse`
- If `CleanupAfterUse` key is configured as `false`, then Baseline will not delete it's working directory `/usr/local/Baseline`.
- The LaunchDaemon will still always be deleted, in order to prevent multiple runs.
- This key defaults to `true` and can be omitted if you wish to keep the previous behavior to delete the Baseline folder.
    
```
<key>CleanupAfterUse</key>
<false/>
```
