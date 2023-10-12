# About
Irony Mod Manager is a new advanced mod manager for Paradox Games, it started out as a Stellaris oriented mod manager at first with plans to add additional games later. Not all of the advanced Stellaris equivalent features might be available for most supported games but that might change depending on community support in these games. In order to have a fully operational conflict solver Irony needs to understand the game structure and whether certain game folders utilize FIOS\LIOS rules.

# Supported Games
| Game                      | Mod Management    | Conflict Solver   | Mod Merging       |
| ------------------------- | :---------------: | :---------------: | :---------------: |
| Crusader Kings III        | Yes               | No                | Yes               |
| Europa Universalis IV     | Yes               | No                | Yes               |
| Hearts of Iron IV         | Yes               | Analysis Only     | Yes               |
| Imperator Rome            | Yes               | No                | Yes               |
| Star Trek Infinite        | Yes               | No                | Yes               |
| Stellaris                 | Yes               | Full              | Yes               |
| Victoria 3                | Yes               | No                | Yes               |

NOTE: Irony only supports versions that the Paradox Launcher also supports

# Supported Platforms
| OS        | Architecture  | Status        |
| --------- | ------------- | ------------- |
| Windows   | `x64`         | Fully Tested  | 
| Linux     | `x64`         | Basic Testing |
| Mac       | `x64`         | Basic Testing |

## Linux & Mac Install Instructions:
#### **Linux**
Extract the .zip file somewhere that you'd like to have Irony installed. Navigate to the folder where you extracted Irony and run the ```chmod +x IronyModManager``` command. That will allow you to execute the app. Finally you can run the app using the ```./IronyModManager``` command.

#### **Mac**
Extract the .zip file to a location you want Irony installed to. Open Terminal.app and cd to the directory you installed to. Run ```chmod +x IronyModManager```. That will allow you to execute the app. Then you can either start the app in Terminal.app with the command ```./IronyModManger``` (the ./ are important!) or double-click the file in Finder.

# Main Features
* Mod Management
    * Searching\Filtering mods
    * Ordering mods alphabetically (A-Z\Z-A)
    * Reordering mods (Move up\down, Move to top\bottom, specifying exact position and drag and drop)
* [Collections](https://github.com/bcssov/IronyModManager/wiki/Collection-Mods)
    * [Export](https://github.com/bcssov/IronyModManager/wiki/Collection-Mods#exporting-collection)
    * [Import](https://github.com/bcssov/IronyModManager/wiki/Collection-Mods#importing-other-collections)
    * [Merge](https://github.com/bcssov/IronyModManager/wiki/Collection-Mods#merging-a-collection)
        * [Basic Merge](https://github.com/bcssov/IronyModManager/wiki/Collection-Mods#basic-merge): This will make all the mods in the collection into a single mod
        * [Compress](https://github.com/bcssov/IronyModManager/wiki/Collection-Mods#compress-merge): This will compress all the mods into their own archives, which can greatly improve load times.
* Conflict Solver
    * Detects conflicts regardless of filename
    * Exports resolved conflict to a separate patch collection
    * Exports patch collection via export\import collection option
    * Filter conflicts by mods
    * Search a generated database of all definitions in analyzed mods

### Video Tutorials
Made by OldEnt:
* Basic intro tutorial: [Watch on Youtube](https://www.youtube.com/watch?v=98dKbDxtqQw)

Made by LordOfLA:
* Video without any captions showing off how to use Conflict Solver in combination with VS Code: [Watch on Vimeo](https://vimeo.com/443078952) 

# Reporting an issue
All software has bugs or glitches if you encountered what seems to be a bug or a glitch please open an issue [here](https://github.com/bcssov/IronyModManager/issues). If you experienced an app crash please submit your app log which can be found in %AppData%\Mario\IronyModManager-Logs directory. If you experienced a glitch please provide detailed steps on how to reproduce the issue.