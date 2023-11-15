## Enable Debug Mode

In order to enable "debug mode" for ReactionAPI one must first go into the *main.lua* and remove the comment statement (--) on the line: **include("reactionAPI_scripts.tools.debug")**, close and reopen the game.

Once enabled you should be seeing these text string being rendered on screen:

![Debug](https://github.com/Guantol-Lemat/Isaac.ReactionAPI/assets/138233404/886eae95-793d-4faa-841d-297fd362bee1)

If not seen, check if there are either any errors(by opening the debug console, or in the *log.txt* file), if the size of the window is big enough to display the entirety of the text, or if you forgot to save the *main.lua* file prior to reopening the game (speaking from experience here).

## Diagnosing Problems

If you are debugging ReactionAPI due to a problem emerged from another mod, the first thing to do is to check whether or not the API properly detects the various items in the room, in order to determine which of the two is the source of the problem.

Every Update Cycle the mod updates three main objects: **CollectibleData** (comprised by collectiblesInRoom, newCollectibles, blindPedestals and shopItems), **cQualityStatus** and **cBestQuality**

These variables are all strictly connected: specifically **cQualityStatus** depends off of **CollectibleData**, and **cBestQuality** is based off of **cQualityStatus**.

As such the main suspect of any miscalculation is **CollectibleData**.

### Simple Diagnosis

For a Quick and Simple Diagnosis to check if the mod main variables are not being properly update, you can attempt to simulate the original situation that caused the problem to emerge, or even better if you still have a saved game with the problematic situation still present.

#### Keybinds

As a way to speed up the process of simulating the original situation you can use certaint keybinds to execute specifc commands

+ F3: Spawn a random Collectible
+ F4: Spawn the Sad Onion Collectible (Useful for testing on a specific Collectible)
+ F5: Get 999 coins (Useful for testing Shop Items)
+ F6: Reroll/Restock Item Pedestals/Shop Items
+ F7: Toggle Curse of the Blind

***INFO:*** You can change the Collectible Spawned by F4 by editing the *reactionAPI_scripts/tools/debug.lua* file, specifically by changing the function:
`cSpawn = function ()
        Isaac.DebugString("Pickup Spawned")
        Isaac.ExecuteCommand('spawn 5.100.#Your_Collectible_ID_Here')
 end` and replacing **#Your_Collectible_ID_Here** with the ID of the collectible you want, see this page of the [Isaac Wiki](https://bindingofisaacrebirth.fandom.com/wiki/Items) for a list of Collectibles and their relative ID.

#### Reading Rendered Values

Once the situation has been replicated, you should see the rendered variables being updated from what they originally were

The most important out of the 5 are: **CollectiblePresence**, **BlindCollectiblePresence** as the others are dependent on these two:

Both of them are bit flags, or in simpler terms, a collection of true or false statements represented as sequential numbers (0 for false and 1 for true).

Each statement represent whether or not a specific "Quality" can be found in the current room (regardless of many Items of that quality are actually present in the room).



### Debugging CollectibleData