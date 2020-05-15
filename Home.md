# Testing Notes
Project is still in an alpha phase in order to avoid any data loss please backup your Documents\Paradox Interactive\Stellaris directory.

# About
Irony Mod Manager is a new mod manager for Paradox Games which at the moment supports Stellaris only but at a later date support for additional games will be added. The games which will be supported are the ones which support the newest Paradox Launcher.

# Supported Platforms
| OS  | Architecture   | Status | Notes |
|---|---|---|---|
| Windows | x64  | Fully tested  | 
| Linux  | x64  | Basic testing | #1 |
| Mac  | x64  | Basic testing |  #2 |

#### Notes:
1. Basic testing has been performed. No testers and no feedback is available at the time of writing this.
2. Extract the .7z file to a location you want Irony installed to. Open Terminal.app and cd to the directory you installed to. Run chmod +x IronyModManager. That will allow you to execute the app. Then you can either start the app in Terminal.app with the command ./IronyModManger (the ./ are important!) or double-click the file in Finder.

# Main Features
* Mod Management
    * Searching\Filtering mods
    * Ordering mods alphabetically (A-Z\Z-A)
    * Reordering mods (Move up\down, Move to top\bottom, specifying exact position and drag and drop)
* Collections
    * Export
    * Import
* Conflict Solver
    * Detects conflicts regardless of filename
    * Exports resolved conflict to a separate patch collection
    * Exports patch collection via export\import collection option

# Reporting an issue
All software has bugs or glitches if you encountered what seems to be a bug or a glitch please open an issue [here](https://github.com/bcssov/IronyModManager/issues). If you experienced an app crash please submit your app log which can be found in Irony Mod Managers logs directory. If you experienced a glitch please provide detailed steps on how to reproduce the issue.