## Software

Irony does not collect or transmit any personal information (or anything system related) without your consent. Even then no information you send is available to me as the developer of Irony. What information you transmit is your IP address which is available to GitHub.

* When you perform an update check a GET request is performed to this address: https://bcssov.github.io/IronyModManager/appcast.xml.
* When you perform a version upgrade Irony downloads updates from the following address: https://github.com/bcssov/IronyModManager/releases/download/v{version}/{filename+extension}

Technical details regarding updates are covered in the Options section and the only time Irony connects online is when it checks for updates (be it automatically or manually). Auto update checks can be turned off at any time in the Options screen also.

## Site

I don't collect any information and any information that is gathered is available to GitHub and not me.

## Removing Irony

1. If you wish to uninstall Irony first you need to determine which version of it you're using; either portable or installer based.

* Portable: Delete the directory where you unpacked Irony.
* Installer (Windows only): Go to add\remove programs and find Irony Mod Manager v{version-info} and select uninstall option.

2. Now you'll want to cleanup any leftovers (Irony settings and downloaded updates). These can be found in %appdata%\Mario directory. Simply remove this directory and you should be set. 

3. (Optional) To remove patch mods go to your game mod directory and remove any folders and descriptor mods prefixed with IronyModManager.