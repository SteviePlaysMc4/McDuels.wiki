McDuels has 9 Gamemodes. Players would be able to battle against other players using these gamemodes. Each gamemode has its own unique features. Each gamemode has its own settings file that can be edited.
 
### Duel1v1<br/>
**Requires 2 players**:

![](https://github.com/SteviePlaysMc4/McDuels/blob/master/Duel1v1%20i.png) ![](https://github.com/SteviePlaysMc4/McDuels/blob/master/RulesGUI.png)![](https://github.com/SteviePlaysMc4/McDuels/blob/master/Request.png)![](https://github.com/SteviePlaysMc4/McDuels/blob/master/Betting.png)
In a Duel1v1 game, Two(2) players will battle against each other. For this gamemode a player must send a duel request to another player by either Shift + RightClick a player or with the command /duel [Player] {Arena}. The Shift + RightClick feature can be disabled in the settings. If the opponent has /duel toggle on, then he/she would be able to receive requests. The other player will then have to use /duel accept to accept the request. 

With this gamemode, the player who creates the game will have the to set the game settings.


There are seven settings which a player can set.

1) **Kits** - Weather or not there kits should be used

2) **GiveBacks** - If items should be given back after a game(If this is set to false then players inventory would be dropped on the ground)

3) **Bets** - Bet for items,money or exp<br/>

4) **GameType** - Players will have to choose between 5 gametypes(Fore more information go to GameTypes page)<br/>

5) **Ranked & UnRanked** - Players will have to choose between Ranked & UnRanked(For more information go to Ranked & UnRanked game page)<br/>

6) **RulesGUI** - Allow/Disallow certain items in a game.<br/>

7) **Rounds Or Lives** - Choose Rounds or Lives.

**Rounds**<br/>
If rounds is selected, players would have the option to choose between 1,3 and 5 rounds. The person who wins the most rounds win. After each round, players is teleported back to spawn and need to wait 5 seconds for the second round to begin. 

**Lives**<br/>
If a player Rounds or Lives

Players might have to select the arena depending how it is set in the settings file.

After these these are selected, the request will be sent. The player will have a certain amount of time to accept the request depending on how much time you have set in the settings.

### Battles
Battle consist of Battle1v1, Battle2v2 and Battle3v3. The only difference between them is 1v1,2v2,3v3.

Battles is a queue game which requires players to join a queue. Players can use /battle join [type] to join a game. When this GUI is opened, players can either choose to create their game with the diamond sword in the last slot or they can join other games that are currently in a queue. If the player decides to join a game, they will either be teleported to the lobby depending on the settings or wait until the game is full. If a player decides to create a game, they will have to set the game settings. 

If a player disabled PlayerCreateGame in the arena.yml then the player will not have to create their game with the diamond sword. The players will join a queue and wait for other players to join

There are five settings which a player can set.

1) Kits
2) GameType
3) Ranked and UnRanked



### DuelBot
DuelBot consist of DuelBot1v1, DuelBot2v2, DuelBot3v3. The only difference between them is 1v1,2v2,3v3.

For this gamemode there will not be any ranked or unranked games.

The same rules that were applied for Battles can be applied for DuelBot. The only difference is that a BotLevel has to be selected when joining or creating a game. 


![](https://github.com/SteviePlaysMc4/McDuels/blob/master/botlevel.png)


### FFA

For this gamemode, each player will be fighting for themselves. The same rules that were applied for Battle can be applied for DuelBots. There will be no ranked and unranked games which this gamemode. 

A maximum and minimum amount of players can be set for a game. By the default the maximum is 8 and minimum is 3. If the game has 3 players the game countdown will start. In that time other players would be able to join the game.


### PartyVsParty


Players will have to be in a party to use this gamemode. For this gamemode, the GameTypes are different. There are 3 gametypes


TeamKills: A team must reach a certain of kills to win the game(Team Kills can be set in PartyVsPartySettings)
LastManStanding: The man standing team wins
UnlimitedKills: A timer will be running. At the end of timer the team with the most kills wins.(Timer can be set in PartyVsPartySettings)

![](https://github.com/SteviePlaysMc4/McDuels/blob/master/partyvspartygametype.png)




The player creating the game will have to select the kit name.
