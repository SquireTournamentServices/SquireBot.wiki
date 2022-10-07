## Overview
Tournament admins have access to nearly all commands, including judge commands.
These admin commands all need to be prefixed with `admin` or `a`.
So, the shortest way to run any admin command is `!t a <command name>`.


### Tournament Names
Just like with the other command categories, SquireBot tries to deduce what tournament you are talking about.
Currently, SquireBot doesn't support assigning an admin to only certain tournaments, so if there are multiple live tournaments in your server, admins will have to provide the tournament name at the end of their commands.


## Info Commands
All the info commands don't affect the tournament in any way.
They provide you with windows into what is going on.

### Status
This command spawns a message that automatically updates with the tournaments.
The updating message contains summaries of the player and match counts, registration status, and more.
You really only need to run this command once per tournament, it is recommended that you have a specific channel for the status to avoid it being lost.

 - Name: `status`
 - Example: `!t a status`

## Registration Commands

### Registration
This command simply toggles if players can perform registration commands (i.e. register, add decks, etc).
Closed registration does not prevent judges and other admins from affecting registration.
This is useful to prevent new players from joining and for allowing new players to join after a tournament starts.

 - Name: `registration` or `reg`
 - Example: `!t a registration closed` or `!t a reg closed`

### Drop
This command drops a player from the tournament.
If they are in any matches, they dropped from those matches.
Dropping a player from a match also removes the tournament role from them.

 - Name: `drop`
 - Example: `!t a drop @DirtyCheater`


## Day-of Commands
These commands are how you directly interact with various components of the tournament.

### Prune Players & Decks
These commands remove players that are not properly registered and remove decks from players if they registered too many.

"Proper registration" is determined by the settings for required deck registration (and minimum deck count) and required check-ins.
Any player that hasn't registered enough decks (if applicable) will be dropped.
Similarly, any player that has not checked in will be dropped too.

When decks are pruned from players, SquireBot keeps the most recent ones.
For example, if you are running an event with Pioneer and Modern components and a player registers a Modern deck, a Pioneer deck, and then another Modern deck, the Pioneer and the second Modern deck will be kept.
Since SquireBot is not a mind reader, it is best that you communicate to your players that they should remove excess decks.

 - Name: `prune players` and `prune decks
 - Example: `!t a prune players`
 - Example: `!t a prune decks`

### Start
This command starts a tournament.
Before a tournament starts, you are unable to pair rounds, players can't join a match making queue, and more.
Once a tournament starts, registration is closed, and you can do those things.

 - Name: `start`
 - Example: `!t a start`

### Pair
This pairs the next round of matches (used only for tournaments with Swiss pairings).
Each new match will have the usual Discord integrations, which you can see [here]().

 - Name: `pair`
 - Example: `!t a pair`

### Create Match
This command manually creates a match.

 - Name: `create-match`
 - Example: `!t a create-match @Player1 @Player2`

### Give Bye
This command gives a player a bye (a free match win).

 - Name: `give-bye`
 - Example: `!t a give-bye @SomePlayer`

### Remove Match
This command "removes" a match from the tournament.
Note that it will still sort of exist, i.e. you can look it up with the match status command.
However, the match will have no bearing on standings or how new rounds will be paired.

 - Name: remove-match`
 - Example: `!t a remove-match 1`

### Freeze & Thaw
Sometimes, you need to stop a tournament from moving forward altogether.
These commands help you with that.
The freeze command temporarily stops the tournament.
You can resume things with the thaw command

 - Name: `freeze` and `thaw`
 - Example: `!t a freeze` and `!t a thaw`

### Cut
This command drops all but the top players (according to the standings).

 - Name: `cut`
 - Example: `!t a cut 10`

### End & Cancel
These commands close a tournament.
The end command is for tournaments that have already started, and the cancel command is for tournaments that haven't.
Both commands will prompt you for confirmation.

 - Name: `end` and `cancel`
 - Example: `!t a end` and `!t a cancel`
