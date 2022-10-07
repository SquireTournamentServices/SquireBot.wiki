## Overview
Judge commands are mostly extensions of player commands.
They provide tournament officials with ways of doing things on a player's behalf.
There are a few additional commands that affect the tournament and provide information about various parts of the tournament that players don't have ready access to.

Lastly, all judge commands are also admin commands.
Tournament admins can do everything that judges can, but there are some commands reserved exclusively for admins

### Tournament Names
Just like with the other command categories, SquireBot tries to deduce what tournament you are talking about. Currently, SquireBot doesn't support assigning an admin to only certain tournaments, so if there are multiple live tournaments in your server, admins will have to provide the tournament name at the end of their commands.


## Info Commands
These commands don't affect the tournament in any way.
Rather, they provide you with windows into the tournament.

### Profile
This command pulls up a player's profile, which includes a deck summary, all their rounds summarized, their status, and more.

 - Name: `profile`
 - Example: `!t a profile @SomePlayer`

### Decklist
This command prints out a full decklist from a player.
Currently, you must use the decks name.

 - Name: `decklist`
 - Example: `!t a @SomePlayer, Some Deck Name`

### Match Status
This command prints out a full summary of a status of a match.
You need to include the match number that you're interested in.

Note that these do not update automatically.

 - Name: `match-status`
 - Example: `!t a match-status 10`

### View Players
This command prints out a list of all registered players.

 - Name: `view-players`
 - Example: `!t a view-players`

### Standings
This command creates an auto-updating message that contains the standings for the tournament.

 - Name: `standings`
 - Example: `!t a standings`


### Raw Standings
This command sends a text file that contains some (or all) of the top players.

 - Name: `raw-standings`
 - Example: `!t a raw-standings all`
 - Example: `!t a raw-standings 25`

## Registration Commands
These commands help players with registration.
Should a player not have Discord, you can add them as a guest, but judges and admins will be in charge of inputting their information for them.

Note that, unlike players, judges can run these commands regardless of the registration status of the tournament.

### Add Deck
This command adds a deck to a player's profile for them.

 - Name: `add-deck`
 - Example: `!t a add-deck @SomePlayer, https://moxfield.com/their_deck`

### Register & Guest
This command is used to register a player on their behalf.
Should you be registering a player that doesn't have Discord, you will need to use the `guest` option.

 - Name: `register`
 - Example: `!t a register @SomePlayer`
 - Example: `!t a register guest "SomePlayer"`

### Remove Deck
This command removes a deck from a player's profile for them.

 - Name: `remove-deck`
 - Example: `!t a remove-deck "Their Deck Name"`


## Day-of Commands

### Time Extension
This command gives a match a time extension.
The first number is the match number, and the second number is the time extension in minutes.

 - Name: `time-extension`
 - Example: `!t a time-extension 10, 15`

### Match Result & Draws
This command sets the number of wins a player had in a match or the number of draws in the match.
This also works for matches that have already been certified.
Because of this, you always need to give the match number.
You only need to give a player's name if you aren't specifying the number of draws

 - Name: `match-result`
 - Example: `!t a match-result @SomePlayer, 10, 2`
 - Example: `!t a match-result draws 10, 2`

### Confirm Result
This command confirms the result of a match on a player's behalf.
Note that you have to include the match number.

 - Name: `confirm-result`
 - Example: `!t a confirm-result @SomePlayer, 10`
