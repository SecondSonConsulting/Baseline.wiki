## General Guidance for Using Baseline with JumpCloud
JumpCloud previously had a community post outlining how to use Baseline with thier platform, however the community or the article appears to have gone away. You can use 
[this link](https://web.archive.org/web/20240523190308/https://community.jumpcloud.com/t5/community-scripts/how-to-baseline-literally-your-macos-in-a-breeze-using-jumpcloud/td-p/3979) to the wayback machine version of that post. This guide was kindly provided by [@jeurgen-kc](https://github.com/juergen-kc). Thank you for your contribution!

## Configuration Profile
Best method is deploy it via a [Custom Policy](https://jumpcloud.com/support/create-mac-or-ios-mdm-custom-configuration-profile-policy) for macOS

## Zero Touch
This can be achieved by deploying the PKG for Baseline via Software Management and assigning it to (Dynamic) Group of Devices. Same applies for the Configuration Profile. Ideally the device will come through DEP/ADE via ABM.
