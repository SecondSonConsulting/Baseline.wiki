Thank you to @precursorca on [Mac Admins Slack](https://macadmins.org)

# General Guidance for Using Baseline with Apple Business

You will need to add your Baseline pkg and your Baseline mobileconfig to a Blueprint.

## Baseline PKG
The Baseline.pkg is added in Devices > macOS Packages

Click the + button and then:
 - Give your pkg a name (e.g. Baseline_Example.com )
 - Provide a public URL where your package resides (e.g. `https://url/to/baseline.pkg`)
 - Enter the SHA-256 Hash (The Apple Business interface has a link right there to show you how to get that)
 - Provide the Bundle ID of the pkg (e.g. com.secondsonconsulting.baseline)
 - Enter the version number (use the one from your pkg)
 - Provide an App Icon (optional)
 - Provide a Description (optional) (e.g. Baseline zero touch deployment tool)

 Then click "Save"

## Mobileconfig

### MCX Payload in iMazing Profile Editor
To configure the payload as MCX when using iMazing Profile Editor, click the "circled ellipses" button on the payload itself and choose "`Managed Client: Forced`"

<img width="800" height="327" alt="Screenshot 2026-04-23 at 9 55 32 AM" src="https://github.com/user-attachments/assets/bbca982f-156f-4db7-a712-53e1b993329e" />

**Your configuration profile must be of the legacy MCX Payload Type.**
i.e. under the key: PayloadContent:

	<key>PayloadType</key>
    <string>com.apple.ManagedClient.preferences</string>

**At time of writing:** Failure to use the MCX configuration style will result in Apple Business rejecting the profile as an unknown payload.

### Uploading the .moblieconfig to Apple Business

**Tip:** The suffix of the profile in the Finder should be .mobileconfig and it should be set to visible in Get Info.

The mobileconfig file is added in: Devices > All Configurations > Custom Setting

Click the + button and the:
 - Choose the Custom Setting and click Next
 - Click the Choose File + and navigate to your mobileconfig file

The platform should automatically poplulate with "macOS"

A description is optional (it will viewable only in Apple Business and not by end users )

Click Next and then Click Save

**Tip:** you may click the elipses (three dot) in the top right to edit the name if it just came up as New Configuration

## Blueprint
You will have to create a Blueprint in: Devices > Blueprints

In that Blueprint you will:
 - add the Baseline PKG you created above under the Apps tab.
 - add the Configuration Profile you create above under the Configurations tab.
 - add the device or devices to receive Baseline Zero Touch Deployment under the Devices tab (this assumes that you already assigned the device to "Built-in Device Management" under Devices > Inventory)