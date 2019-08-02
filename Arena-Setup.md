An arena is one of the first things which needs to be created before dueling. Without an arena a player would not be able to duel.

**NOTE**<br/>
Only one arena can only be used per game.

This is a list of arenas which can be created for the specific gamemodes

**Arena Types:**

Battle1v1<br/>
Battle2v2<br/>
Battle3v3<br/>
PartyVsParty<br/>
Duel1v1<br/>
FFA<br/>
DuelBot1v1<br/>
DuelBot2v2<br/>
DuelBot3v3<br/>
Global(Supports all Types)<br/>

[] - Requires an argument

{} - Optional


**Steps in making an arena**

Create arena:<br/>
/arena create [ArenaName] [Type] {Sumo}

Set spawn 1:<br/>
/arena setspawn [ArenaName] 1

Set spawn 2:<br/>
/arena setspawn [ArenaName] 2

Set Spectate spawn<br/>
/arena setspawn [ArenaName] Spectate

Set End spawn<br/>
/arena setspawn end

**Use /arena create [ArenaName] [Type] [Sumo] to create sumo arenas**

**Two Sumo arenas has been created by default. To load these arena's do /arena load SumoSmall or /Arena load SumoBig Case Sensitive.**

**The endspawn is the location where the players would be teleported to after a game. **

**FFA NOTE**<br/>
For FFA, more spawns may be required. Depends on the FFA max players set in the FFASettings file, this will determine the amount of spawns needed.(Default players need is 8 and 4 players is needed to start, Min players is 2 and Max players is 10)

/arena setspawn [ArenaName] [SpawnNumber]

**How to save a Schematic**

1. This requires WorldEdit<br/>
2. Type //wand and Left click on the lower corner and right click on the top corner the arena.<br/>
3. Type //copy<br/>
4. Now Type /Arena schematic [ArenaName]<br/>

Once a schematic is found for the arena, After each game the map will be reset to the schematic which was saved.

Use /arena load [ArenaName] to load arenas