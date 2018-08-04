If you want to get players statistics, use this.

<br>McDuelsAPI api = McDuelAPI.API();
<br>int kills = api.getKills(player);
<br>int deaths = api.getDeaths(player);
<br>int lost = api.getLost(player);
<br>int won = api.getWon(player);
<br>double kdr = api.getKdr(player);
<br>int elo = api.getGlobalElo(player);
<br>int selo = api.getElo(player, type);
<br>boolean IsPlayerInGame = api.isPlayerInGame(player);

**There are Five Elo Types:**
<br>Duel1v1
<br>Battle1v1
<br>Battle2v2
<br>Battle3v3
<br>Global

By upload the external jar plugin to your eclipse, this will be able to work.
