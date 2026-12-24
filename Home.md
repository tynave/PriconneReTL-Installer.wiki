# <img src="https://github.com/tynave/PriconneReTL-Installer/blob/master/PriconneReTLInstaller/Resources/Item_Jewel_Art.ico"> Welcome to the PriconneReTL-Installer wiki!

An installer/updater GUI for the [PriconneRe-TL](https://github.com/ImaterialC/PriconneRe-TL) english patch.  
Make installing, updating and removing the unofficial english patch for Princess Connect Re:Dive japanese version easier.

Based on [PriconneTL_Updater](https://github.com/touanu/PriconeTL_Updater) by [touanu](https://github.com/touanu)

You can download the latest version here:  
https://github.com/tynave/PriconneReTL-Installer/releases/latest

**Please note that this wiki will be constantly updated and information contained here will always reflect the latest version.**

## Disclaimer

**Use at your own risk.**  

Although the application has been thoroughly tested, bugs, errors or undesired operation may happen.  

The author takes no responsibility for any eventual damage, data loss or any other negative effect cause by the above listed occurences or any misuse of the application.

All assets used in this application are properties of CyberAgent, Inc., Cygames, Inc. / their respective creators.

## Changelog

### [2.4.0 - Selectable download assets](https://github.com/tynave/PriconneReTL-Installer/releases/tag/2.4.0)

**Additions:**  
- Selectable download assets  
When installing/updating/reinstalling the TL patch, if there are normal and compressed texture assets available, a popup Will show, allowing to select which version you would like to install.

<p align="center"><img src="https://github.com/tynave/PriconneReTL-Installer/blob/master/PriconneReTLInstaller/Resources/wiki/selectversion.png"></p>

**Changes:**  
- Fix Start button behavior in certain situations.

### [2.3.1 - Fix TL patch asset detection](https://github.com/tynave/PriconneReTL-Installer/releases/tag/2.3.1)

**Changes:**  
- Change the way the installer detects the patch assets.  
The installer didn't consider multiple archives in the TL patch release so far, but in the future the TL patch might contain more than one version to implement compressed textures.
For now, this fix defaults to download the normal version of the patch if it detects multiple ones.
A future update will make them selectable.

### [2.3.0 - GitHub token support, logic change in checking if the game is running](https://github.com/tynave/PriconneReTL-Installer/releases/tag/2.3.0)

**Additions:**  
- GitHub token support  
Added interface to set GitHub fine-grained Access token for increased API rate and in some cases better download speeds.   
Refer to the [wiki page](https://github.com/tynave/PriconneReTL-Installer/wiki/7.-Settings-menu#github-api-settings) for details and to [GitHub help](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token) on how to create / manage tokens.

**Changes:**  
- On special request, change the logic of detecting how the game is running.  
Average users should not see any difference here, the installer now checks if the game is running from the install directory set in the DMM config.
- Installer target platform is now x64 (64 bits OS)

### [2.2.0 - DMM Config file check](https://github.com/tynave/PriconneReTL-Installer/releases/tag/2.2.0)

**Additions:**  
- DMM config file setting
Added a user setting to store the path of the DMMGamePlayer config file (dmmgame.cnf) which is used to determine the game path and version.
The setting is populated with the default path (%APPDATA%\dmmgameplayer5\dmmgame.cnf) upon the first launch of this version of the installer.
- Set DMM config file path
The installer now checks the DMM Config file in the user setting, and if the file is not found, it prompts the user to search the file manually.
The selected path will be used moving forward (unless the file is moved again.)

### [2.1.0 - Modloader info panel, new self-update form](https://github.com/tynave/PriconneReTL-Installer/releases/tag/2.1.0)

**Additions:**  
- New self-update form  
The simple popup about a new installer version release has been replaced with a dedicated form to display the changelog and allow to download the latest release package.  
Refer to the Wiki for more details.
- Modloader version display  
Added labels to display the modloader version included in the tl patch seperately. Also adds notifications on the modloader being outdated / modloader version not matching the game version.  
Refer to the Wiki for more details.

**Changes:**
- UI Changes:
  - Changed the way the game and patch information is displayed on both the manual Installer and the AutoUpdater.  
Added modloader version labels. Added icon and notification texts to display modloader discrepancies.  
  - Reordered Help / About menu items.
- Functional changes:
  - Added "Github Rate Limit Info" option to the Help / About menu. Refer to the Wiki for details.
  - Changed the window drag logic to make it more responsive (was task based before, got rid of that)  
  - Changed event handlers of several UI items (tooltips, main menu labels, etc...)
  - Improved error handling when web-related tasks fail (eg. failiure getting patch and modloader versions)

### [2.0.1 - Persistent "Show Logs" checkbox, more I/E settings](https://github.com/tynave/PriconneReTL-Installer/releases/tag/2.0.1)

**Additions:**  
- The state of the "Show Logs" checkbox is now stored in the user settings and is persistent.

**Changes:**
- Functional changes:
  - Added the state of the "Show Logs" checkbox and the "Check for Installer Updates on Startup" to the exportable/importable settings.
  - Improved the error reporting when GitHub API rate limit is hit. (Not likely to happen with normal use)
- UI Changes:
  - Updated the text of the Import/Export interface to reflect the newly added settings

### [2.0.0 - AutoUpdater, check for installer updates](https://github.com/tynave/PriconneReTL-Installer/releases/tag/2.0.0)

**Additions:**  
- AutoUpdater  
Merged the functionality of the old [PriconneReTL-AutoUpdater](https://github.com/tynave/PriconneReTL-AutoUpdater) plugin and [PriconneReTL-AutoUpdaterApp](https://github.com/tynave/PriconneReTL-AutoUpdaterApp) into the Installer.  
The plugin and app are not usable anymore due to the new modloader working different, and are thus deprecated.
You can now run the Installer with a specific command line argument to use it as a automatic installer / updater.
Refer to the [wiki](https://github.com/tynave/PriconneReTL-Installer/wiki/8.-Autoupdater) for more details.
- Added a new function to check for a new version of the Installer on startup and notify the user if there is one.

**Changes:**
- UI Changes:
  - Removed the old "AutoUpdater Installer" interface, replaced it with a new function to create an AutoUpdater shortcut.  
Main menu button has been renamed to "Create AutoUpdater Shortcut" accordingly.
  - Added "Check for Installer Updates on Startup" option to the "Help/About" menu, where you can toggle the update check.
  - Removed "Save Changes" button from the "Launcher Settings" interface, as changes are now automatically saved.
- Functional changes:
  - Removed _AutoGeneratedTranslations.txt from the list of ignored files.  
The file is used to collect / save the translations that the MTL (machine translation) engines translate, to avoid re-translating them over and over again. However, this file takes precedence over regexes, so if something has been translated by MTL, and later regexed, the regex won't work until the old translation is in this file. So it is advised to periodically purge this file. The TL patch release contains and empty file, so every time an update comes, the file will be overwritten with an empty one now. If you have the file in the ignored file list from a previous installer version, and you are not using it for anything specific, it is advised to remove it from the ignore list.
  - Fix: "Version.txt" cannot be added to the list of ignored files from now. (I hope noone wanted to actually :D)
  - Fix: the Start button is not staying active anymore after a completed operation and when no operation is selected.
  - Settings on the "Launcher Settings" interface, such as the selected launcher and the shortcut are now saved automatically. 

### [1.5.0 - UI changes, config file handling changes, launcher settings interface](https://github.com/tynave/PriconneReTL-Installer/releases/tag/1.5.0)

**Additions:**
- Added a confirmation window when trying to uninstall or reinstall the translation patch, with a notification showing if ignored and config files will be removed or kept.
- Added a new user setting to retain the launcher type selected.

**Changes:**
- UI Changes:
  - Replaced the Humming font with the NunitoBold font that was used in the globar version of Priconne. Just to have it nice and neat and matching with the TL patch. :) And it scales much better with latin letters :D
  - Rearranged the information area on top, showing game version also no beside game path.
  - Removed "Remove Interops" checkbox (and functionality) as it is obsolete since the latest modloader version.
  - Added a checklistbox when selecting the "Remove Config Files" option for selecting which config files to be removed individually.
  - Changed "Set DMMGamePlayerFastlauncher shortcut" interface to "Launcher Settings".
  - Launcher selector moved to the "Launcher Settings" interface. Selected launcher will be now saved as user setting and retained.
  - Changed "Help" submenu in "Help / About" menu to "Github Wiki page", menu is now pointing to the [wiki](https://github.com/tynave/PriconneReTL-Installer/wiki) instead of the repo.
  - Tooltips are now bubble tooltips (looking like speech bubbles)
- Functional changes:
  - Removed Bepinex.cfg from the list of config files. 
  This file needed to be changed on the latest modloader release, and caused issues if the old version was being kept. 
  Most users never modify this, so from now, this file will also be removed and replaced with the one in the TL patch.
  If you are an advanced user and have modified something in it (eg. enabling console, changing log levels, etc.) you can add it to the list of ignored files to have it preserved.
  - Removed the ability to delete the generated interops from appdata. Not needed anymore with the new modloader.
  - When uninstalling or reinstalling the patch, config files to be removed can now be selected individually.
  - When running an operation now, all checkboxes are disabled until the operation has finished.
  - Exported user settings now also contain the laucher selected.


### [1.4.0 - DMMGameFastLauncher launch mode change, Import / Export User Settings](https://github.com/tynave/PriconneReTL-Installer/releases/tag/1.4.0)

**Important notice: Updating from version before 1.4.0!**
Up till version 1.3.0 the application assembly / executable was not strong named / signed, which makes it unable to pertain saved user settings through different versions. This was an oversight when designing the application, but has been fixed in 1.4.0.
**When updating from version 1.3.0 to any never version, please take note of your settings (list of ignored files and the state of the Launch Game checkbox) and re-set them in the new version. This is only needed once, any version of the application going forward from 1.4.0 will retain the user settings, meaning using any subsequent never version will carry over the settings.** 

**Additions:**
- New approach on DMMGamePlayerFastLauncher. Now uses the shortcut made by the DMMGamePlayerFastLauncher app to be compatible with bot 4.x and 5.x versions. Added new interface to set shortcut.
- New interface to export and import installer user setting (Launch checkbox state, list of ignored files, shortcut to DMMGamePlayerFastLauncher)
- Added PriconneTLFixup.cfg to the list of config files (Just for safety if by any mistake the confg file gets added to the translation patch)

**Changes:**
- UI Layout Changes:
  - Changed "Edit Ignored Files" button to "Settings", moved the "Edit Ignored Files" option to a submenu of "Settings", along with the two new interfaces.
  - Added "lit" effect to all active buttons when hovered.
  - Added label to display installer version number.

Again many thanks to @Kevga for the feedback / bug report about the DMMGameFastLauncher, and for the continous support in development / testing!

### [1.3.0 - Add AutoUpdater Installer and Edit Ignored Files interfaces](https://github.com/tynave/PriconneReTL-Installer/releases/tag/1.3.0)

**Additions:**
- New interface to modify list of ignored files. Useful for users who would like to modify files that are part of the translation patch and want to keep them safe from updates or uninstallation.
- New interface to install/update/uninstall [PriconneReTL-AutoUpdater](https://github.com/tynave/PriconneReTL-AutoUpdater) and [PriconneReTL-AutoUpdaterApp](https://github.com/tynave/PriconneReTL-AutoUpdaterApp)

**Changes:**
- UI Layout Changes
Removed tooltips from menu buttons on the top of the main window, instead added a label showing the menu button functions when hovering above them.

**Fixes:**
- Implemented process check for the game.  
The installer will now not allow any operation to be performed when the game is running.
Thanks to @Kevga for pointing out this flaw! 

### [1.2.0 - Add game launch capability, change install/update logic](https://github.com/tynave/PriconneReTL-Installer/releases/tag/1.2.0)

**Additions:**  
- Added the capability to launch the game.  
Can select the default DMM Game Player, or DMMGamePlayerFastLauncher, if available.

**Changes:**
- Modified Install / Update logic
These are not default operations anymore when starting the updater, can be deselected as well, so the installer can also be used to only launch the game.
- UI Layout Changes
Modified layout of the UI to accomodate changes and additions:
Removed operation description label, moved descriptions into tooltip, visible when hovering the ? bubble icon beside the opearation label.
Added Launch Game checkbox and launcher selector combobox.  
- Removed Newtonsoft.Json.xml from release. Only needed for development.

**Fixes:**
- Fixed local version validation regex.
- Fixed a bug in form closing handling when a file removal process is in progress.

**Known bugs:**
- The installer currently does not check if the game is running while performing any operation.
Please refrain from operating it while the game is running. Will be fixed in the next release.

### [1.1.0 - Font fix, logic change](https://github.com/tynave/PriconneReTL-Installer/releases/tag/1.1.0)

**Changes**
- Dropped single-exe approach in favor of the embedded fonts. Custom font should now load without installing the font file.
- Modified the logic of the Update and Reinstall operations.  
File deletion now happens after the latest release has been donwloaded, to avoid loss of the currently installed files if an error happens during download.   
Thanks to @Kevga for pointing this out!

### [1.0.0 - Initial Release](https://github.com/tynave/PriconneReTL-Installer/releases/tag/1.0.0)

Initial Release.

