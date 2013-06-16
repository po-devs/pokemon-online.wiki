# Script Functions

The script functions are properties of the sys object (with one or two exceptions) and they allow you to interface with the C++ code in a safe way.

Some are deprecated and should not be used in new code, those are listed [here](https://github.com/po-devs/pokemon-online/wiki/Deprecated-Server-Script-Functions).

### Engine

```js
sys.enableStrict()
```
Changes a bunch of things to throw errors instead of warnings and may cause deprecated functions to stop working.

### Utility
```js
timerID = sys.setTimer(call, time, repeats)
```
Calls the code in ```call``` after ```time``` milliseconds. If ```repeats``` is true then this call repeats itself until unset. Gives a ```timerID``` that can be used to unset the timer.

```js
sys.unsetTimer(timerID)
```
Cancels a timer function

```js
sys.unsetAllTimers()
```
Good for dealing with buggy scripts sometimes.

### File I/O

```js
sys.exists(filename) 
```
Returns if the file exists.

```js
sys.read(filename) // also sys.getFileContent
```
Returns the content of the file.

```js
sys.write(filename, content) // also sys.writeToFile
```
Clear the content of the file and write that.

```js
sys.append(filename, content) // also sys.appendToFile
```
Append content to the content of the file.

```js
sys.rm(filename) // also sys.deleteFile
```
Delete the file

```js
sys.writeObject(filename, object, cpr)
```
Writes ```object``` to ```filename``` after serializing and compressing at compression level ``cpr``. ```cpr``` can be omitted.

```js
sys.readObject(filename)
```
Reads an object from ```filename```


```js
sys.getVal(file, key)
```
Returns the variable stored in the file with that key.

```js
sys.saveVal(file, key, value)
```
saves a variable to a file so it'll still be there after a server restart.

```js
sys.removeVal(key, file)
```
deletes the variable in the file.

```js
sys.getValKeys(file)
```
Returns an array of keys stored (without values) of the file.

```js
sys.exec(filename)
```
Executes a file as javascript. This has advantages in that it properly handles backtraces, whereas evaluating code read from a file does not.

### Messages

```js
sys.clearChat()
```
Clears server's message window.


```js
sys.changeAnnouncement(html)
```
Changes announcement in the config and updates it for all players.

```js
sys.getAnnouncement()
```
Gets the announcement in the config.


```js
print(variable1, variable2, ...)
```
Displays the content of the variables in the server's mainchat.

```js
sys.sendAll(message, channelId)
```
sends a message to the mainchat. If optional channelId is not present, will send a message to all channels.

```js
sys.sendHtmlAll(message, channelId)
```
sends a message to the mainchat. It will be displayed in html. If optional channelId is not present, will send a message to all channels.

```js
sys.sendHtmlMessage(playerId, message, channelId)
```
sends a message only to the mainchat of that player. It will be displayed in html. If optional channelId is not present, will send a message to the user on all his channels.

```js
sys.sendMessage(playerId, message, channelId)
```
sends a message only to the mainchat of that player. If optional channelId is not present, will send a message to the user on all his channels.

```js
sys.setAnnouncement(html, playerId)
```
changes announcement. If optional playerId is not specified all players will see updated announcement.

### Players

```js
sys.avatar(player_id)
```
returns player's avatar id. Will return null if player is not logged it.

```js
sys.auth(player_id)
```
returns the authority level of that player.

```js
sys.away(player_id)
```
is player away? Will return undefined if player is not logged in.

```js
sys.ban(player_name)
```
bans someone in DB. Use kick() manually if needed.

```js
sys.battling(player_id)
```
returns true or false depending on if the player is battling.

```js
sys.changeAvatar(playerId, avatarId)
```
will set player's avatar to avatarId.

```js
sys.changeAuth(player_id, new_auth)
```
changes the auth of the player to the new auth. Player must be online.

```js
sys.changeAway(player_id, away)
```
changes the "business" of that player.

```js
sys.changeDbAuth(player_name, new_auth)
```
changes the auth of the player in the DB to the new auth. If a player is online effective auth will not change until s/he logs off or changeAuth() called.

```js
sys.changeInfo(player_id, new_info)
```
temporary changes player's challenge window info to new_info (HTML).

```js
sys.changeName(player_id, new_name)
```
Temporarily changes player's name to new_name. New player is not created. No uniqueness check is performed. Server window will not be updated. Use at your own risk.

```js
sys.changeRating(name, tier, new_rating)
```
Changes the rating of a player in that tier.
```js
sys.changeTier(player_id, team, tier)
```
Changes a user's tier.

```js
sys.clearPass(name)
```
Removes the password associated to that name.

```js
sys.hasLegalTeamForTier(player_id, team, tier)
```
returns true or false depending on if the player has a team valid for this tier.

```js
sys.id(player_name)
```
returns the id of the player with that name.

```js
sys.ip(player_id)
```
returns the IP of that player

```js
sys.hostName(player_ip, name)
```
Works like webCall. This functions returns the hostName of the player.

```js
sys.kick(player_id)
```
kicks that player.

```js
sys.ladderEnabled(player_id)
```
returns true or false depending on if that player has ladder enabled.

```js
sys.ladderRating(player_id, tier)
```
returns the ladder rating of that player. If tier is not specified current one will be used.

```js
sys.loggedIn(player_id)
```
returns true or false depending on if the player is logged in or not.

```js
sys.name(player_id)
```
returns the name of the player with that id.

```js
sys.ranking(player_id)
```
returns the ranking of that player in his tier.

```js
sys.ranking(name, tier)
```
returns the ranking of that player for that tier.

```js
sys.ratedBattles(player_id)
```
number of rated battles player did.

```js
sys.ratedBattles(name, tier)
```
number of rated battles player did in a given tier.

```js
sys.resetLadder(tier)
```
reset all players rankings in the selected tier and update them on the server.

```js
sys.synchronizeTierWithSQL(tier)
```
reloads all the ratings of the tier from the SQL database and updates all the ratings of the people of the tier on the server.

```js
sys.tier(player_id, team)
```
returns the tier of that player.

```js
sys.unban(player_name)
```
unbans a name.

```js
sys.updatePlayer(player_id)
```
updated changed player data for all player in server (after changing Pokémon with script for example, so the correct team is shown in the challenge window). This is not needed for changeInfo as is does that automatically.

## Scripting

```js
sys.changeScript(newScript, triggerStartUp)
```
changes the script with the content. Can be used with webCall or getFileContent to do cool stuff. If optional triggerStartUp is true serverStartUp event will be triggered after loading a new script.


```js
sys.eval(script)
```
runs the script given in parameter. Returns the result.

```js
sys.stopEvent()
```
if called before an event occurs, if possible, stop the events from happening. If called in an event that starts by "before", stops the event from happenning. For example, if called in beforeChatMessage, the message of the player won't display. If called in beforeLogIn, the player won't be allowed to log in. If called in beforeChallengeIssued, the challenge won't be issued.

```js
sys.system(command)
```
tell the underlying OS to run the command line.

### Web

```js
sys.synchronousWebCall(url)
```
calls the web url given, waits for the reply, and returns the reply.

```js
sys.synchronousWebCall(url, args)
```
calls the web url given with the args as POST arguments, waits for the reply, and returns the reply.

```js
sys.webCall(url, script)
```
calls the web url given, and when the reply is received runs the script given in parameter. At that moment the variable "resp" will contain the response of the web server.

```js
sys.webCall(url, script, args)
```
calls the web url given with the args as POST arguments, and otherwise behaves the same way as the previous function.

## Information

```js
sys.ability(num)
```
returns ability name by its id.

```js
sys.abilityNum(abilityName)
```
returns ability id by its name.

```js
sys.aliases(ip)
```
returns an array of users for that IP.

```js
sys.banList()
```
returns an array of banned user names.

```js
sys.dbAuth(name)
```
returns the authority from the member in the database with that name.

```js
sys.dbAuths()
```
returns an array of names of people whose auth is superior to 0.

```js
sys.dbIp(name)
```
returns the ip from the member in the database with that name.

```js
sys.dbLastOn(name)
```
returns the last date of appearance of that person as shown in the Control Panel.

```js
sys.dbExpire(name)
```
Returns the amount of days left for the account with the specified name to expire. 

```js
sys.dbRegistered(name)
```
returns if the name is registered with a password or not.

```js
sys.dbExpire(name)
```
Returns the amount of days until a player expires in the database.

```js
sys.dbExpiration()
```
Returns the amount of days that the account will stay if it's inactive.

```js
sys.gen(pokenum)
```
gives the Pokémon's generation.

```js
sys.getColor(id)
```
gets a user's hex code for color.

```js
sys.getTierList()
```
returns an array of tiers.

```js
sys.hiddenPowerType(gen, hpdv, attdv, defdv, spddv, sattdv, sdefdv)
```
returns type id for given DVs.

```js
sys.item(num)
```
returns the name of the item.

```js
sys.itemNum(name)
```
returns the number of the item.

```js
sys.maxAuth(ip)
```
returns the maximum authority associated to that IP.

```js
sys.move(num)
```
returns the name of the move.

```js
sys.moveNum(name)
```
returns the num of the move.

```js
sys.nature(num)
```
returns the corresponding nature.

```js
sys.natureNum(name)
```
returns the number corresponding to that nature.

```js
sys.numPlayers()
```
returns the number of players online.

```js
sys.playerIds()
```
return an array containing the ids of all the players online. You can use this function in your sendall scripts, masskick, etc.

```js
sys.pokeAbility(poke_id, slot, gen)
```
returns id of an ability that Pokémon can have. slot is either 0, 1, or 2 (which ability to return). gen is optional and last gen is used when omitted. Will return undefined if Pokémon is unknown or slot is out of range.

```js
sys.pokemon(num)
```
returns the name of the Pokémon.

```js
sys.pokeNum(name)
```
returns the number of the Pokémon.

```js
sys.pokeType1(pokeId, gen)
```
returns Pokémon's primary type id. If optional gen is not specified last supported Generation will be used.

```js
sys.pokeType2(pokeId, gen)
```
returns Pokémon's secondary type id. If optional gen is not specified last supported Generation will be used. Returns 17 (i.e. type() from it would be "???") if there is none.

```js
sys.totalPlayersByTier(tier)
```
returns the total number of players that are ranked in that tier.

```js
sys.type(id)
```
returns Pokémon type's display name by id.

```js
sys.typeNum(typeName)
```
returns Pokémon type's id by name.

```js
sys.weather(weatherId)
```
returns weather name by id.

```js
sys.weatherNum(weatherName)
```
returns weather id by name. weatherName can be "hailstorm", "rain", "sandstorm", "sunny", and "normal".

## Team

```js
sys.changePokeAbility(player_id, team, slot, ability_num)
```
Changes ability of a Pokémon in selected slot.

```js
sys.changePokeGender(player_id, team, slot, gender)
```
Changes gender of a Pokémon in selected slot. gender must be either 0 (neutral), 1 (male), or 2 (female).

```js
sys.changePokeHappiness(player_id, team, slot, new_value)
```
new_value must be in [0..255] range.

```js
sys.changePokeItem(player_id, team, pokeSlot, itemnum)
```
Changes the item of the Pokémon in that slot.

```js
sys.changePokeLevel(player_id, team, pokeSlot, pokeLevel)
```
Changes the level of the Pokémon in that slot.

```js
sys.changePokeMove(player_id, team, pokeSlot, moveSlot, movenum)
```
Changes the move of that Pokémon in that moveslot (move slots range from 0 to 3).

```js
sys.changePokeName(player_id, team, slot, name)
```
Changes name of a Pokémon in selected slot.

```js
sys.changePokeNature(player_id, team, slot, nature)
```
Changes the nature of a Pokémon in selected slot.

```js
sys.changePokeNum(player_id, team, pokeSlot, pokeNum)
```
Changes the Pokémon in that slot (eg 150 = Mewtwo), slots range from 0 to 5.

```js
sys.changePokeShine(player_id, team, slot, new_value)
```
new_value is either true or false.

```js
sys.compatibleAsDreamWorldEvent(player_id, team, slot)
```
Checks if the Pokémon is a valid male DW Pokémon (no breeding moves).

```js
sys.hasDreamWorldAbility(player_id, team, index)
```
Returns true if a Pokémon in the team is using a DW ability. Returns false otherwise.

```js
sys.hasTeamItem(player_id, team, itemnum)
```
Returns true or false depending if one Pokémon in the team has that item.

```js
sys.hasTeamMove(player_id, team, movenum)
```
Returns true if the team has a Pokémon with that move or false otherwise.

```js
sys.hasTeamPoke(player_id, team, pokenum)
```
Returns true or false depending if that player has that Pokémon in his team.

```js
sys.hasTeamPokeMove(player_id, team, pokeslot, movenum)
```
Returns true or false depending if that Pokémon has the move or not.

```js
sys.indexOfTeamPoke(player_id, team, pokenum)
```
Returns the slot of the Pokémon in the team or undefined if the Pokémon is not found.

```js
sys.indexOfTeamPokeMove(player_id, team, pokeslot, movenum)
```
Returns the slot of the move in the moveset of that Pokémon in the team or undefined if the move is not found.

```js
sys.changeTeamPokeDV(player_id, team, slot, stat, newValue)
```
stat's DV for the selected Pokémon will be set to newValue.

```js
sys.changeTeamPokeEV(player_id, team, slot, stat, newValue)
```
stat's EV for the selected Pokémon will be set to newValue.

```js
sys.teamPoke(player_id, team, slot)
```
Returns Pokémon in the team of that player at that slot (slots start from 0).

```js
sys.teamPokeAbility(player_id, team, slot)
```
Returns Pokémon's ability id in a specified team slot.

```js
sys.teamPokeDV(player_id, slot, team, stat)
```
Returns DV (IV) of Pokémon in a specified slot for specified stat.

```js
sys.teamPokeGender(player_id, team, slot)
```
Returns gender of a Pokémon in a specified slot.

```js
sys.teamPokeEV(player_id, team, slot, stat)
```
Returns EV of Pokémon in a specified slot for specified stat.

```js
sys.teamPokeItem(player_id, team, pokeslot)
```
Returns the item of that Pokémon (slots start from 0).

```js
sys.teamPokeLevel(player_id, team, pokeslot)
```
Returns the level of the Pokémon in that slot.

```js
sys.teamPokeMove(player_id, team, pokeslot, moveslot)
```
Returns the move of the Pokémon of the team of that player (slots start from 0).

```js
sys.teamPokeNature(player_id, team, pokeslot)
```
Returns the nature of the Pokémon in that slot.

```js
sys.teamPokeNick(player_id, team, pokeslot)
```
Returns Pokémon's nickname.

## Server management and configuration

These functions affect server globally.

```js
sys.exportMemberDatabase()
```
saves all the members database to a file called members.txt, which would be imported on next restart if the SQL database were empty of players.

```js
sys.exportTierDatabase()
```
saves all the tiers database (ratings) to files called tier_NameOfTier.txt, which would be imported on next restart if the SQL database were empty for those tiers

```js
sys.makeServerPublic(flag)
```
makes server public if flag parameter is true. Private if false.

```js
sys.memoryDump()
```
prints a state of the memory, was used to evaluate the memory consumption.

```js
sys.modifyBaseStat(poke_id, stat, value)
```
will change Pokémon's base stat to specified value (0-255).

```js
sys.modifyMovePower(moveNum, power, generation)
```
will change move's power to given 'power' value (0-255). 1 will cause zero damage but still counts as attacking move (unlike 0). If optional 'generation' is not specified last supported Generation will be used.

```js
sys.modifyMoveAccuracy(moveNum, accuracy, generation)
```
will change move's accuracy to given 'accuracy' value. If optional 'generation' is not specified last supported Generation will be used.

```js
sys.modifyMovePP(moveNum, pp, generation)
```
will change move's PP to given 'pp' value. If optional 'generation' is not specified last supported Generation will be used.

```js
sys.modifyMovePriority(moveNum, priority, generation)
```
will change move's priority to given 'priority' value (from -128 to 127). If optional 'generation' is not specified last supported Generation will be used.

```js
sys.modifyPokeAbility(poke_id, ability_slot, ability_id, gen)
```
will change given Pokémon's ability globally. ability_slot is either 0, 1, or 2. gen is optional and equals to last supported gen by default. Team Builder info will not be changed however.

```js
sys.modifyTypeChart(attacker_type_id, defender_type_id, modifier)
```
will modify type chart for server. modifier must be one of the following strings"none", "ineffective", "normal", "effective".

```js
sys.reloadTiers()
```

```js
sys.shutDown()
```
shuts down the server (after calling the serverShutDown() event).

```js
sys.updateRatings()
```
updates all ratings (has something to do with rating decay).

## Helpers

```js
sys.rand(min, max)
```
returns a random number between min inclusive and max exclusive (like rand(0, 4) will return 0, 1, 2 or 3).

```js
sys.time()
```
returns the number of seconds elapsed since 1 Jan 1970.

## Channels

It is advised to allow the user to have at least one channel open at all times. Naturally, the server won't allow a user to leave a channel if it's the last channel open, but it's possible with scripts. If a user has no channel open, he has a blank screen replacing main chat, players list, and battles list, and it's not very nice.

```js
sys.channel(channelId)
```
returns the name of that channel.

```js
sys.channelId(channelName)
```
return channel's id by name.

```js
sys.channelIds()
```
returns an array of channel ids.

```js
sys.channelsOfPlayer(playerId)
```
an array of channel ids a player is on.

```js
sys.createChannel(channelName)
```
creates an channel with that name. The channel won't be destroyed until one player logs on that channel and off when he's the only player online. Returns the id of the create channel.

```js
sys.existChannel(channelName)
```
returns true if a channel with that name exists.

```js
sys.isInChannel(playerId, channelId)
```

```js
sys.isInSameChannel(player1, player2)
```

```js
sys.kick(playerId, channelId)
```

```js
sys.playersOfChannel(channelId)
```
an array of players for a channel.

```js
sys.putInChannel(playerId, channelId)
```
forces a player to join a channel. Will bypass the 7 channels limit.

## Battle setup

Use these functions ONLY in battleSetup event and only with battle_id it'll pass to you. Otherwise things will break.

```js
sys.inflictStatus(battle_id, to_first_player, slot, status_id)
```
will apply status condition to first player if to_first_player is true. To second one otherwise. Available statusesparalyze (1), sleep (2), poison (5), freeze (3), burn (4), fine (0) and KO (31).

```js
sys.prepareWeather(battle_id, weather_id)
```
makes it so a specified weather is already in place when battle starts. This weather will not end by itself but still can be changed with weather changing moves.

## Battles

```js
sys.forceBattle(player_id_1, player_id_2, clauses, mode, is_rated)
```
will force battle between 2 players.
