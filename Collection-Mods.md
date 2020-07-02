![collectionmods](https://user-images.githubusercontent.com/5864390/79087490-b3bad900-7d3f-11ea-8ef9-e41bcca15abf.jpg)

Collection Mods section is where you manage all mods that are going to be enabled in the game. In this section you can manage your load order, check for conflicts and of course apply the mod collection. 

IMPORTANT: Before you do anything if the collections section dropdown is empty your first step is to create a new collection.

### Creating a collection
First time you take a look at this section you will notice that the dropdown is empty. In order to be able to manage your mods press the "+" button next to the dropdown in order to create one. A new screen will be opened prompting you to enter a new collection name.

![newcol](https://user-images.githubusercontent.com/5864390/79087770-a81be200-7d40-11ea-9e56-4feb980a9451.jpg)

### Deleting a collection
In order to delete a collection press the "-" button next to the dropdown. You will be prompted to confirm the action. This action is irreversible and will delete your collection patch mod as well.

### Exporting Collection
Export button will prompt you on the location where to export your collection. Export function will:
1. Export the collection data (name, mod order)
2. Export the patch collection mod (if available)

Notes: 
- The collection which will be exported is the currently selected one in the dropdown
- Collection is exported as a zip file

### Importing Collection
Import button will prompt you on the location of the exported collection. Once a collection is selected for import it will:
1. Import the collection data
2. Import the patch collection mod (if available)

Notes:
These actions will overwrite any existing collection data by that name. This means it will overwrite the existing collection mod order, and it will delete any existing patch collection mod and overwrite with the one from the package.

### Importing other collections
Next to the import button you'll notice the "..." button. Clicking on it will allow present you with 2 options:
1. Import from Paradoxos. This will import a valid paradoxos collection and its associated load order into Irony.
2. Import from the game. Irony will read the dlc_load.json and import its load order under a new collection name called "Paradox".

### Duplicating a collection
Just click on the duplicate button and Irony will generate a new collection using the windows file explorer copy file naming scheme. Or in short a number will be appended to the copied collection.

### Renaming a collection
Just click on the rename button and the same screen will be opened as when creating a new collection. Just enter a new name for your collection and hit the OK button. Your collection and patch collection will be modified acordingly.

### Merging a collection
If you click on the merge button Irony will begin the merging process. The following things will happen:
1. Irony will initiate a process similar to what conflict solver is doing. It will load all mods and analyze and breakdown their definitions.
2. Irony will create a new empty collection, the name will be the same as the name of the collection you're merging; with a Merged suffix being appended.
3. Irony will create a new mod under all which content will be dumped (the mod name will be the same as that of the merged collection)

### Searching Mods
Unlike Filter Mods in Installed Mods section searching mods will highlight a match. Use the up\down buttons next to the textbox to navigate up\down. The search mods also performs a partial search by name or remote id.

### Sorting Mods
Mods can be sorted by toggling the collection mod name column header. The grid supports sorting by mod name column header only.

### Reordering Mods
The reordering can be done by using the numeric up and down textbox buttons, by directly editing the position number in the textbox or by draging and dropping the mod item.

### Saving Options
The application will remember all of your options as soon as you perform an operation. What is remembered is the following:
1. Sort order
2. Search Mods text

### Applying Collection
In order to reflect the collection on the game the collection must be applied this can be done by clicking the apply button. By doing so the changes should be reflected in the Paradox Launcher as well. The mod visual mod order that is applied to Paradox Launcher is as follows:
1. All enabled mods are applied according to the load order set in the Collection Mods section.
2. All other mods that are in the Installed Mods section are set according to the order that is selected in Installed Mods section.

NOTE: Making any changes via Paradox Launcher will not be reflected in the Irony Mod Manager. In order to make any changes to mod order you must use the Irony Mod Manager for that.

### Launching game
Depending on what you set in the options section Irony will run the specified executable when you toggle the launch game command.

### Conflict Solver
Clicking this button will initiate conflict solver. If this is your first time you will be prompted with a small dialog to select a mode:
* Default (this is the mode that was used in 1.0 version and in this mode Irony will respect the descriptor.mod dependencies tag and ignore mods that superseded mods via this tag)
* Advanced (in this mode Irony will not respect the dependencies tag and instead it will treat these as conflicts)

NOTE: Once a mod is set for the collection there is no supported way of switching to another version 

Please note that this might take some time and might consume a lot of memory (depending on the number of mods being used). For more about conflict solver please see Conflict Solver section.

NOTE:
If you ran the conflict solver once and you've modified the collection please rerun the conflict solver again to allow Irony to clean up the patch mod.

### Context Actions
By right clicking on a Mod you can perform the following actions:

* Auto focus

You can toggle whether the listbox will autoselect a moved object. This can result in the UI jumping to track the newly selected option.

* Open Mod File/Directory

It opens the mod location in file explorer.

* Open Mod Url

It opens the mod homepage in the browser.

* Open in Steam

It opens the mod homepage in the steam app.

* Copy Mod Url

It will copy the mod homepage url to the clipboard.