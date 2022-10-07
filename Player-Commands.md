## Overview
All player commands are tournament subcommands.
As such, they all need to be prefixed with `!tournament` or, for short, `!t`.

Like all commands, if you need a quick reference for how to use a command, you can use the `!sb-help t <command name>`.

### Tournament Names
In general, SquireBot tries to be smart and figure out what tournament you are talking about.
For you (the players), this is easy.
If you are sending a command inside a server, and you are registered in exactly one tournament hosted by that server, you don't have to specify the tournament.
Similarly, if you are sending a message via DMs, and you are registered in exactly one tournament total, you don't have to specify the tournament name.

In other cases, you do need to include it.
Luckily, for all tournaments, it is the last thing you include.
Easy to remember!

## General Commands

### List
This command simply lists all the tournaments in a given server.

 - Name: `list`
 - Example: `!t list`


## Registration Commands

### Register
This command registers you for a tournament.
This is an exception to the "include tournament name" rule.
If there are multiple tournaments in the server, you need to provide the name of the tournament that you would like to join.

 - Name: `register`
 - Example: `!t register`

### Profile
This command prints out a summary of all of your tournament information, including:
 - Your tournament status
 - The names of all the decks you've registered
 - All opponents that you have faced
 - The matches you are in as well as their status

 - Name: `profile`
 - Example: `!t profile`

### Name
This command sets your gamer tag, which is included in the pairings message.
This is useful when the tournament is online instead in paper.

 - Name: `name`
 - Example: `!t name`


### Add Deck
This command adds a deck to your profile in a tournament.
You must include a name for your deck and a link to it.
Currently, SquireBot will only pull decks from [Moxfield](https://www.moxfield.com/).
This will change in the future.

You can use this command in DMs

 - Name: `add-deck`
 - Example: `!t add-deck My Deck, https://moxfield/decks/my_deck`
 - Note: SquireBot does **not** check the legality of your deck. That is up to you!

### Decks
This command prints out a summary of your decks.

You can use this command in DMs

 - Name: `decks`
 - Example: `!t decks`


### Decklist
This command prints out a type-sorted decklist

You can use this command in DMs


 - Name: `decklist`
 - Example: `!t decklist My Deck`


### Remove Deck
Removes a deck from your profile in a tournament.

You can use this command in DMs

 - Name: `remove-deck`
 - Example: `!t remove-deck My Deck`


### Drop
This command drops you from a tournament.

 - Name: `drop`
 - Example: `!t drop`
 - Note: This command requires confirmation. SquireBot will ask you if you are sure. You can respond with `!yes` or `!no`.


## Day-of Commands


### Ready & Unready
These two commands are used in fluid pairing tournaments (i.e. tournaments that use a match-making queue).

 - Names: `ready` or `lfg` and `unready` or `leave-lfg`
 - Example: `!t lfg`


### Match Result
This command is used to record all the games that happen in a match.
If you won a game, you simply need to give the number of games that you won.
If there were any draws, any player can give that number.

 - Name: `match-result`
 - Example: `!t match-result 2` (you won two games)
 - Example: `!t match-result draw 1` (your match had 1 draw)


### Confirm Result
Every match in SquireBot needs to be confirmed by all players.
If you confirm the result of a match and then the match's result changes, your confirmation will be cleared.

 - Name: `confirm-result`
 - Example: `!t confirm-result`


