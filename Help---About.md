# Check for Installer Updates on Startup
You can toggle this option on and off to have the installer check if there is a new version of it available.
If checked, the installer will check for a new version on every startup, and displays the form below if it finds a new version:

<p align="center"><img src="https://github.com/tynave/PriconneReTL-Installer/blob/master/PriconneReTLInstaller/Resources/wiki/selfupdatewindow.png"></p> 

If the menu option was unchecked, checking it also triggers the update check.

## Functions

<img src="https://github.com/tynave/PriconneReTL-Installer/blob/master/PriconneReTLInstaller/Resources/dlbutton.png" height="40">  

Use this button to download the latest installer version.
After ressing the button, a savedialog is displayed to select the path to save the compressed installer package.

<img src="https://github.com/tynave/PriconneReTL-Installer/blob/master/PriconneReTLInstaller/Resources/cancel.png" height="40">

Cancel update and close the self-update form.

# Github API Rate Limit Info
Displays a popup with information about the Github API rate limits.  
The installer uses API calls to Github's API to get information. Github provides 60 API calls per hour without login.
For general operation, this should be more than enough, but if by any means you need to operate the installer repeadetly within an hour, you may run out of API calls.  
If you get an error message about the API rate limit hit, you can check the time of the reset here.

<p align="center"><img src="https://github.com/tynave/PriconneReTL-Installer/blob/master/PriconneReTLInstaller/Resources/wiki/apiratelimitinfo.png"></p> 

# Github Wiki page
Selecting this option opens this Wiki page.

# About
Shows the version number of the installer as well as some legal statements.