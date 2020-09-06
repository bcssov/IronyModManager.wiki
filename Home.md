# About
Irony Mod Manager is a new advanced mod manager for Paradox Games, it started out as a Stellaris oriented Mod Manager at first with plans to add additional games later. Not all of the advanced Stellaris equivalent features might be available for most supported games but that will change depending on community support in these games. In order to have a fully operational conflict solver or advanced mod merging Irony needs to understand the game structure and whether certain game folders utilize FIOS\LIOS rules.

# Supported Games
| Game  | Mod Management   | Conflict Solver | Basic Mod Merging | Advanced Mod Merging |
|---|---|---|---|---|
| Crusader Kings III | yes  | no  | yes | no
| Europa Universalis IV | yes  | no  | yes | no
| Hearts of Iron IV | yes  | no  | yes | no
| Imperator Rome | yes  | no  | yes | no
| Stellaris | yes  | yes  | yes | yes

# Supported Platforms
| OS  | Architecture   | Status | Notes |
|---|---|---|---|
| Windows | x64  | Fully tested  | 
| Linux  | x64  | Basic testing | #1 |
| Mac  | x64  | Basic testing |  #2 |

#### Notes:
1. Extract the 7z file somewhere that you'd like to have Irony installed. Navigate to the folder where you extracted Irony and run the ```chmod +x IronyModManager``` command. That will allow you to execute the app. Finally you can run the app using the ```./IronyModManager``` command.
2. Extract the .7z file to a location you want Irony installed to. Open Terminal.app and cd to the directory you installed to. Run ```chmod +x IronyModManager```. That will allow you to execute the app. Then you can either start the app in Terminal.app with the command ```./IronyModManger``` (the ./ are important!) or double-click the file in Finder.

# Main Features
* Mod Management
    * Searching\Filtering mods
    * Ordering mods alphabetically (A-Z\Z-A)
    * Reordering mods (Move up\down, Move to top\bottom, specifying exact position and drag and drop)
* Collections
    * Export
    * Import
    * Merge (as of 1.2 version)
* Conflict Solver
    * Detects conflicts regardless of filename
    * Exports resolved conflict to a separate patch collection
    * Exports patch collection via export\import collection option
    * Filter conflicts by mods
    * Search a generated database of all definitions in analyzed mods

### Video Tutorials

* Basic intro tutorial: [Tutorial on Youtube](https://www.youtube.com/watch?v=98dKbDxtqQw)

Made by OldEnt

* Video without any captions showing off how to use Conflict Solver in combination with VS Code: [Tutorial on Vimeo](https://vimeo.com/443078952) 

Made by LordOfLA

# Reporting an issue
All software has bugs or glitches if you encountered what seems to be a bug or a glitch please open an issue [here](https://github.com/bcssov/IronyModManager/issues). If you experienced an app crash please submit your app log which can be found in Irony Mod Managers logs directory. If you experienced a glitch please provide detailed steps on how to reproduce the issue.