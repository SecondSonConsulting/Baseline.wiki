# Baseline
![Baseline-Progress](https://user-images.githubusercontent.com/106293503/215353375-baee3354-9cf8-463b-b92d-65fde266498c.png)
An MDM agnostic zero touch or light touch solution for macOS. 

By leveraging SwiftDialog, Installomator, and original code, Baseline provides an automated way to install applications and run scripts. Configure the behavior of Baseline via a mobileconfig file. Baseline will install packages, scripts, and Installomator labels as defined in the configuration profile.

## Requirements
- macOS 12 or newer
- An installation PKG for the project (Either the provided PKG or your own.) OR The raw script run through whatever means you see fit.
- A configuration profile defining what Installomator labels, Packages, and/or Scripts you wish to run