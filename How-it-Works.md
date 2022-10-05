## Overview
SquireBot is a part of the larger Squire ecosystem.
As such, it uses the same tournament model that the rest of the Squire systems do.
If you want a more in-depth explanation of how Squire models tournaments, you can find that [here]().

Presented here is a minimal version of that model and how it interacts with Discord.
This should provide you with a good enough understanding to run our first, simple tournament (like a 3-round Swiss tournament for FNM).

If you would like more in-depth examples, see the Examples page of this wiki.


### Tournament Model
The Squire tournament model aims to be as flexible as possible and provided tournament organizers (TOs) the ability to customize their tournaments on the fly.
It does this by breaking the tournament into several distinct pieces that can be customized by you (on a tournament-by-tournament basis).
The main two pieces are the tournament's pairing system and the tournament's scoring system.

Currently, SquireBot supports Swiss and Fluid pairings.
Squire's swiss pairings take the traditional two-player pairing model and extend it to work for any number of players.
This is most commonly used to pair pods of 4 players for EDH.
In fact, both pairing methods (and all future methods will) support arbitrarily large pods.
Fluid pairings are akin to match-matching queues.
Players announce that they are ready to play in a round, and when SquireBot can pair a pod, it does so.


### Discord Integration
SquireBot uses Discord throughout the tournament process (and even before).

For starters, when you set up SquireBot in your server (which can be done with the `!setup` command if you're the server owner), SquireBot will create two channels and two roles. The channels will be a text channel called `match-pairings` and a category called `matches`. Information like new match pairings and round warnings will be sent to the `match-pairings` channel.
Meanwhile, the `matches` category is where match channels will be located.
You have the option to have SquireBot make text and/or voice channels for each match.

The roles that SquireBot gates who can use certain commands.
Folks with neither role can only use player commands, which let them join and navigate tournaments.
Anyone with the "Judge" role will have access to a greater range of commands.
Most judge commands are for helping players, which ask registering them, adding decks for them, and confirming their match results.
Lastly, folks with the "Tournament Admin" role have near complete control over tournaments.
This includes everything from creating, running, and ending tournaments as well as setting default settings for tournaments that your server holds.

SquireBot also allows you to set defaults unique to your guild.
Let's say you only run two-player French EDH Fluid pairing tournaments with custom scoring settings in your server.
You can set all these settings so that new tournaments created in your server will have these defaults.
You can, of course, change any of these on a tournament-by-tournament basis too.

During tournaments, SquireBot has several features to help you communicate with and organize players.
Every tournament has a role, in the form of `<tournament name> Player`.
When players register for the tournament, SquireBot will assign them that role.
You can use this role to gate areas of your server to players of a specific tournament as well as ping them during announcements.
Once you pair a pod of players (or a whole round), SquireBot will create roles (and channels if you want) for each match.
These roles will be named `Match <match number>`.
If you want SquireBot to also create channels for matches, those channels will be gated by that role (judges and tournament admin will also have access).
SquireBot will also send a message that pings each match.
The message will contain an embed with all the match information as well as an auto-updating timer.
Warning messages are also sent out to players when there are 5, 1, and no minutes left in the match.

Lastly, to ensure you have as much control over our tournament as possible, SquireBot gates command usage by location.
Only a select number of commands can be used outside of servers.
The most notable of these exceptions is the `add-deck` command.
Moreover, no one can send a command in one guild that will affect a tournament in another guild.
This ensures that your tournaments can (almost) exclusively be changed by commands sent from within your server.


## Squire Integrations
Since the Squire ecosystem is very young and very much growing, there are no integrations with other systems.
This will, eventually, change.