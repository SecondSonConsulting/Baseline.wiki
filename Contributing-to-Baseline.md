## How to Contribute
First of all, if you want to contribute features or bug fixes, thank you! Your contributions are appreciated.

## Pull Requests Go Against the `dev` Branch
The `main` branch of this project is reserved for final/published releases of Baseline. 

The `dev` branch is where I am merging pull requests (from outside contributors or myself) which have been tested and plan to be included in the next official Release.

If you clone this project with the intention of contributing to it, please create your branch using the `dev` branch as the source, and then submit your Pull Requests to that `dev` branch.

## Translating Baseline default messaging
We've had requests for multi-language support. While all messaging can be configured in a profile, it can be helpful to have multiple languages supported by default. As of May 2024 this is not yet built in, but can be added if good translations are submitted.

### How to provide translations to be included
1. Open an Issue on this Github repo
1. Provide the "Common name" of the language being provided (i.e. English)
1. Provide the language identifier Apple uses to identify this language
     1. To get this, add this language to your Mac and run `defaults read .GlobalPreferences AppleLanguages`
1. Provide appropriate translations for each of the default messages listed below.
     1. Please consider that messaging should be gender neutral, professional, and grammatical.
1. Provide any additional context we may need in order to understand the request or special needs for this language set.
1. Provide a complete set of translations, directly beneath the english sentences in the code block below. We can't add the translation without a full set.


**Do not submit translations created via AI or traditional translation websites.**

**Please only submit if you are a native or fluent speaker of the language, or if the translations were provided to you by a native or fluent speaker.**

### Baseline Default Messaging
```bash
# List View Title
"Your computer setup is underway"

# Primary List View message
"Feel free to step away, this could take 30 minutes or more."

# Logout sentence for List View
"You will be logged out when it's ready for use."

# Restart sentence for List View
"Your computer will restart when it's ready for use."

# Success View Title
"Your computer setup is complete"

# Success View LogOut Message
"You must log out before you can begin using your computer."

# Success View LogOut Button
"Log Out Now"

# Success View Restart Message
"Your device needs to restart before you can begin use."

# Success View Restart Button
"Restart Now"

# Success View No Logout/Restart Message
"Your device is ready for you."

# Success View No Logout/Restart Button
"OK"

# Fail View Title
"Your computer setup is complete"

# Fail View LogOut/Restart Message
"Your computer setup is complete, however not everything was installed as expected. Review the list below, and contact IT if you need assistance."

# Fail View Restart Button
"Restart Now"

# Fail View LogOut Button
"Log Out Now"

# Fail View No Logout/Restart Button
"OK"

```
## You Don't Have to be a Git Pro
If any of the above doesn't make sense, but you've been able to fix a bug or create an enhancement, don't worry too much. Reach out to me on Slack (or here) and we can get it sorted out.