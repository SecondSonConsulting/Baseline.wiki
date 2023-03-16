## Configuring `Restart`
- By default, Baseline forces a restart on the device upon completion of all tasks. If you do not want this, you can add a boolean key of `Restart` and provide the value `false`
    
```
<key>Restart</key>
<false\>
```

- If this key is provided, the device is not forced to restart and the final dialog window will not include a timer.

## Configuring `ExitCondition`
- Define a file or folder path as a string.
- If this file or folder exists on the computer running Baseline, the script will exit quietly
- Use this if your deployment method lacks the ability to scope as needed, and prevent Baseline from running on computers you do not want it to run on.
- You can have one of your defined Scripts create a "completion file" and then use this key to have Baseline check for completion before proceeding.
- Do not escape whitespace with a backslack, quoting paths with spaces is fine but not required.

```
<key>ExitCondition</key>
<string>/Applications/Google Chrome.app</string>
```