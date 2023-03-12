Baseline is designed to work off of a configuration profile. This configuration profile should be of the "System" scope/type.

If using the provided PKG, or an unmodified version of `Baseline.sh`, then the preference domain/payload type should be defined as `com.secondsonconsulting.baseline`

See the [Example Configuration Profiles](https://github.com/SecondSonConsulting/Baseline/tree/main/ExampleConfigurationFiles) folder on the project for reference.

## Using iMazing Profile Editor
Currently Baseline is not included in the iMazing Profile Editor default repository. When the initial feature set is complete, there will be a pull request to make this happen.

For now, you can utilize iMazing by downloading the plist file in the [Profile Manifest](https://github.com/SecondSonConsulting/Baseline/tree/main/ProfileManifest) folder of this Github repo and then following the "Simple customization" instructions to get it in place on your workstation: https://imazing.com/guides/imazing-profile-editor-working-with-custom-preference-manifests

## Using a .plist File Instead of a Configuration Profile
For advanced use cases, it may make more sense to use a .plist file than a mobileconfig file. You can modify the `BaselineConfig` variable in the script and define a custom location for a .plist file which contains your desired Baseline configuration. 