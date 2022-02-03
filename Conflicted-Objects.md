![1](https://user-images.githubusercontent.com/5864390/80548619-a0547280-89bb-11ea-81e7-b44b67cb5968.jpg)

Conflicted Objects view contains a game logic hierarchy of all detected conflicts. Selecting a conflict is easy as opening the dropdown and selecting a conflicted hierarchy folder.

![2](https://user-images.githubusercontent.com/5864390/80548632-a4809000-89bb-11ea-8c70-ae3be08f2bf1.jpg)

After that use the listbox to select a definition.

![3](https://user-images.githubusercontent.com/5864390/80548625-a34f6300-89bb-11ea-9b81-d994d7d882d2.jpg)

# Reset Indicators

Irony by default resets any conflicts if it detects they were modified (i.e a mod file was updated by mod author). The reset happens to bring the change to your attention. These reset conflicts are now indicated on the conflicted objects listbox. 

* Red border around a conflicted object indicates that the reset conflict was previously resolved item
* Yellow border around a conflicted object indicates that the reset conflict was previously ignored item

To toggle the listbox to only show these items you can toggle this option in the Mod Filter.

# Invalid Objects

From time to time Irony can detect what appears to be an invalid definition, this data is gathered by utilizing underneath excellent CWTools. Such errors indicate that a file potentially has an issue and may not perform in the game. These objects can be found in the dropdown under "Invalid" section. By selecting an invalid section you can see the details of the parsing error on the right hand side.

![4](https://user-images.githubusercontent.com/5864390/80548868-0a6d1780-89bc-11ea-9f00-faf48f4cf45f.jpg)

# For mod developers
If you believe your mod was flagged incorrectly you can write a comment in your script ```# Dear Irony please fallback to simple parser``` and this will force Irony to not use CWTools parser but will instead switch to a less sensitive parser.
