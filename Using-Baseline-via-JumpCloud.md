This guide was kindly provided by [@jeurgen-kc](https://github.com/juergen-kc). Thank you for your contribution!

## General Guidance for Using Baseline with JumpCloud
[Link](https://community.jumpcloud.com/t5/community-scripts/how-to-baseline-literally-your-macos-in-a-breeze-using-jumpcloud/td-p/3979) to Community Post. 

## Configuration Profile
Best method is deploy it via a [Custom Policy](https://jumpcloud.com/support/create-mac-or-ios-mdm-custom-configuration-profile-policy) for macOS

## Zero Touch
This can be achieved by deploying the PKG for Baseline via Software Management and assigning it to (Dynamic) Group of Devices. Same applies for the Configuration Profile. Ideally the device will come through DEP/ADE via ABM.
