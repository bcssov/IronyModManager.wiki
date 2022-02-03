This function can be accessed within the conflict solver just toggle the Mod Filter button. It allows you to filter out conflicts from only selected mods. 
Please note that some mods still might show due to intersecting conflicts with other mods. For example if you exclude Mod A but Mod B is not excluded it'll still show Mod A conflicts due to intersecting rule with Mod B conflicts being included.

Aside from this there are several options:
1. Ignore Game Conflicts (on by default). If you toggle this option off Irony will show conflicts with game objects which can increase conflict count by a significant margin. This is useful if you want to update a mod to a newer version of the game (ex. migrating mod from 3.2 version of Stellaris to 3.3 version).

2. Show Self Conflicts (off by default). If you toggle this option Irony will show conflicts in mods which conflict by itself. This means that certain mods declare the same object 2 or 3 times (be it intentional or accidental).

3. Show Only Reset Conflicts (off by default). If you toggle this option Irony will show conflicts only which were reset or will be reset (depending on the Conflict Solver mode). This option can be left on because it will only take effect if a conflict resolution was reset; otherwise it will be treated as being turned off internally. Please note that if this option is toggled on any other filters that were set in mod filters is ignored (in scenarios where the filter can take effect).

![2020-06-26_21-07-28](https://user-images.githubusercontent.com/5864390/85892351-12e1a300-b7f1-11ea-8d37-17d0a0ae7771.png)
