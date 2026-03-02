# Using Baseline via Iru formerly Kandji
> Big thanks to [@rderewianko](https://github.com/rderewianko) for providing this guide.

## General Guidance

1. **Enrollment Blueprint** — All devices are enrolled into a shared "enrollment" blueprint containing the Baseline PKG, the Baseline configuration profile, your ADE enrollment settings, and any Self Service library items that Baseline will trigger during onboarding.
2. **Baseline triggers them** — The Baseline configuration profile references those library items by calling `kandji library` with the item's UUID. Baseline acts as the orchestrator, running each item in sequence with a progress UI shown to the user.
3. **Blueprint Switcher** — Once Baseline completes, the [Kandji Blueprint Switcher](https://github.com/kandji-inc/support/blob/main/Scripts/blueprint-switcher/README.md) script moves the device from the enrollment blueprint into its final destination blueprint (e.g. by department or role), which then applies any remaining enforced configurations.

> **Why not use [InstallApplication](https://developer.apple.com/documentation/devicemanagement/install-application-command)?** Kandji does not expose the MDM `InstallApplication` command, so apps cannot be silently pushed during enrollment. Instead, Baseline triggers them as Self Service library items after the user logs in. This means the user will briefly see the desktop before Baseline launches and takes over — this is expected behavior and is consistent with other onboarding tools like Liftoff.

---

## Configuration Profile

Baseline is configured via a `.mobileconfig` file with the payload type `com.secondsonconsulting.baseline`. The profile can be uploaded directly to Kandji as a **Custom Profile** — no signing is required.

### Delivering the Profile

1. In Kandji, go to **Library → Add Library Item → Custom Profile**.
2. Upload your `Baseline.mobileconfig` file.
3. Scope it to your enrollment blueprint.

### Profile Structure

Each item in the `Scripts` array calls a Kandji library item by UUID. The critical detail here is separating the binary (`ScriptPath`) from its arguments (`Arguments`) — do **not** put the full command string in `ScriptPath`. You must also include `-F` as an argument.

**Correct:**
```xml
<dict>
    <key>DisplayName</key>
    <string>Installing Google Chrome</string>
    <key>Icon</key>
    <string>https://upload.wikimedia.org/wikipedia/commons/thumb/e/e1/Google_Chrome_icon_%28February_2022%29.svg/60px-Google_Chrome_icon_%28February_2022%29.svg.png</string>
    <key>AsUser</key>
    <false/>
    <key>ScriptPath</key>
    <string>/usr/local/bin/kandji</string>
    <key>Arguments</key>
    <string>library YOUR-LIBRARY-ITEM-UUID-HERE -F</string>
</dict>
```

**Incorrect** (will fail — Baseline tries to execute this as a binary path and missing `-F` argument):
```xml
<key>ScriptPath</key>
<string>/usr/local/bin/kandji library YOUR-LIBRARY-ITEM-UUID-HERE</string>
```

### Finding a Library Item's UUID

1. In Kandji, open the library item.
2. The UUID is visible in the browser URL:
   `https://subdomain.kandji.io/library/auto-apps/YOUR-LIBRARY-ITEM-UUID-HERE`

Alternatively, you can reference the item by name using `--item "AppName"` instead of a UUID. The `-F` flag forces reinstallation even if the item is already present, which is recommended during onboarding.

### Common Pitfalls

**Baseline keeps re-opening** — If Baseline is repeatedly triggering after it has already completed, this is likely caused by Kandji's audit and enforce behavior re-applying the configuration profile. Ensure the Baseline configuration profile is not set to continuously enforce in Kandji, as this will cause Baseline to re-run every time the profile is reapplied.
> **Note:** You can use the Baseline [`ExitCondition` feature](https://github.com/SecondSonConsulting/Baseline/wiki/Defining-Additional-Features#configuring-exitcondition) to help mitigate this as well.

**Empty script entries** — A `<dict>` in the `Scripts` array that is missing `ScriptPath` or `DisplayName` will cause Baseline to error. This can happen when copying/pasting entries and leaving a partial block behind. Every `<dict>` in the array must be a complete entry.

**Broken icon URLs** — Icon URLs are easy to accidentally corrupt (e.g. extra text appended when copying from a browser). A broken icon URL won't stop Baseline from running, but the item will show no icon in the progress dialog. Verify your icon URLs load in a browser before adding them to your profile.

### Example Full Profile

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>PayloadContent</key>
	<array>
		<dict>
			<key>PayloadDisplayName</key>
			<string>Baseline</string>
			<key>PayloadIdentifier</key>
			<string>com.secondsonconsulting.baseline.YOUR-UUID-HERE</string>
			<key>PayloadType</key>
			<string>com.secondsonconsulting.baseline</string>
			<key>PayloadUUID</key>
			<string>YOUR-UUID-HERE</string>
			<key>PayloadVersion</key>
			<integer>1</integer>
			<key>ProgressBar</key>
			<true/>
			<key>Restart</key>
			<false/>
			<key>Scripts</key>
			<array>
				<dict>
					<key>DisplayName</key>
					<string>Installing Google Chrome</string>
					<key>Icon</key>
					<string>https://upload.wikimedia.org/wikipedia/commons/thumb/e/e1/Google_Chrome_icon_%28February_2022%29.svg/60px-Google_Chrome_icon_%28February_2022%29.svg.png</string>
					<key>AsUser</key>
					<false/>
					<key>ScriptPath</key>
					<string>/usr/local/bin/kandji</string>
					<key>Arguments</key>
					<string>library --item "YOUR-LIBRARY-ITEM-UUID-HERE" -F</string>
				</dict>
				<dict>
					<key>DisplayName</key>
					<string>Switching Blueprint</string>
					<key>AsUser</key>
					<false/>
					<key>ScriptPath</key>
					<string>/usr/local/bin/kandji</string>
					<key>Arguments</key>
					<string>library YOUR-BLUEPRINT-SWITCHER-ITEM-UUID-HERE -F</string>
				</dict>
			</array>
		</dict>
	</array>
	<key>PayloadDescription</key>
	<string>Baseline Profile</string>
	<key>PayloadDisplayName</key>
	<string>LZ - DEP - Baseline</string>
	<key>PayloadIdentifier</key>
	<string>org.example.YOUR-UUID-HERE</string>
	<key>PayloadOrganization</key>
	<string>Your Organization</string>
	<key>PayloadType</key>
	<string>Configuration</string>
	<key>PayloadUUID</key>
	<string>YOUR-UUID-HERE</string>
	<key>PayloadVersion</key>
	<integer>1</integer>
</dict>
</plist>
```

---

## Zero Touch

For a fully automated zero-touch flow:

1. Download the latest `Baseline.pkg` from the [Baseline releases page](https://github.com/SecondSonConsulting/Baseline/releases).
2. In Kandji, go to **Library → Add Library Item → Custom App**.
3. Upload the `Baseline.pkg` and configure it as follows:
   - **Installation:** Install once per device
   - **Self Service:** Off
   - **Installer type:** Installer Package
   - **Restart after successful install:** Off
4. Scope it to your enrollment blueprint.
5. Add the **Baseline configuration profile** to the same enrollment blueprint via **Library → Add Library Item → Custom Profile**. The profile must be present on the device before Baseline will run, so ensure it is not excluded from ADE enrollment.
6. When a device enrolls via ADE, Kandji will install the configuration profile during Setup Assistant. Once the user reaches the desktop, Kandji will install the Baseline PKG, and the Baseline LaunchDaemon will trigger automatically.

---

## Manual

If you need to re-run Baseline manually (e.g. for testing or reprovisioning a device):

> **Note:** Before re-running, ensure `CleanupAfterUse` is set to `false` in your configuration profile. If it is set to `true`, Baseline will delete the configuration profile after the first run and won't be able to run again.

1. Ensure the Baseline configuration profile is still installed on the device.
2. Run the following in Terminal:

```bash
sudo /usr/local/Baseline/Baseline.sh
```

---

## Blueprint Switcher

[Kandji Blueprint Switcher](https://github.com/kandji-inc/support/blob/main/Scripts/blueprint-switcher/README.md) is used to move a device from the enrollment blueprint into a role- or department-specific blueprint once Baseline finishes.

Configure Blueprint Switcher as a custom script in Kandji and add it to either your `Scripts` array or your `FinalScripts` array. Like `Scripts`, `FinalScripts` is an array of items that run in sequence — the difference is that `FinalScripts` run silently after the main Scripts have completed, with no progress UI shown to the user. Blueprint Switcher is a good candidate for `FinalScripts` since it is an implementation detail the user doesn't need to see. See the [Blueprint Switcher README](https://github.com/kandji-inc/support/blob/main/Scripts/blueprint-switcher/README.md) for setup and configuration details.

```xml
<dict>
    <key>DisplayName</key>
    <string>Switching Blueprint</string>
    <key>AsUser</key>
    <false/>
    <key>ScriptPath</key>
    <string>/usr/local/bin/kandji</string>
    <key>Arguments</key>
    <string>library YOUR-BLUEPRINT-SWITCHER-ITEM-UUID-HERE -F</string>
</dict>
```

> **Tip:** Place the Blueprint Switcher last so it only runs after all apps and scripts have completed successfully. If an earlier item fails and Baseline exits early, the device stays in the enrollment blueprint, which is a safe fallback.
