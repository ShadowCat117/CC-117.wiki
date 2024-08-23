CC-117 features 3 types of commands, those being Information, Management and Verification commands.
Most Information commands work with no setup, but some do require setup which is acomplished with the Management commands. Both Verification commands do require setup.

Commands marked with a `*` will require the admin role, or a role above it in the hierarchy, to run.

Any command inputs that are guild or player identifiers are case insensitive, however if it fails then try again with a case sensitive input.

# Information Commands
* `/activehours` Takes in 1 input which is a guild identifier (name or prefix) and will return the average number of online players in that guild at each hour and the average number of players who are the guild rank of captain or above at each hour. By default this is displayed in the UTC timezone and sorted by activity (most to least active hour) but you can change the timezone and sort to be time (00:00 - 23:00). This preference will be saved next time you run the command.
* `/bannedplayers` Lists the players who have been added to your guilds ban list.
* `/checkfordemotions*` Using the set promotion requirements, this command will determine who in your guild is not eligible for their current rank. It will take into account any exempt players if added.
* `/checkforinactivity*` Using the inactivity thresholds set, this command will determine who in your guild is eligible to be kicked for inactivity. It will take into account any custom inactivity thresholds set.
* `/checkforpromotions*` Using the set promotion requirements, this command will determine who in your guild is eligible to be promoted to the next guild rank. It will take into account any exempt players if added.
* `/demotionexceptions*` This will show you a list of all the players you have added to your demotion exceptions.
* `/guildstats` Takes in 1 input which is a guild identifier (name or prefix) and will return some generic guild stats followed by some stats about each member of that guild, ordered by their contributed XP.
* `/inactivityexceptions*` This will show you a list of all the players you have added to your inactivity exceptions.
* `/lastlogins` Takes in 1 input which is a guild identifier (name or prefix) and will return a list of all the members of that guild ordered by how long it has been since they last logged in. It also shows their guild rank and highest character level.
* `/online` Takes in 1 input which is a guild identifier (name or prefix) and will return the current online players in the guild along with their guild rank and current world. It will also show which world the guild is most active on, if more than 1 player is on a world and if any members are in streamer mode, the most recent logins will be shown.
* `/playerbanner` Takes in 1 input which is a player username and will generate an image displaying some stats for that player, including their wars, total level and playtime.
* `/promotionexceptions*` This will show you a list of all the players you have added to your promotion exceptions.
* `/promotionprogress` Takes in 1 input which is a player username and using the set promotion requirements will return the progress towards that players next rank.
* `/sus` Takes in 1 input which is a player username and uses their stats to determine a "sus" level. Mainly used for determining if a user is an alt account.
* `/trackedguilds` Returns a list of all guilds added to your tracked list and displays their average online members across a day, as well as how many of those are at the rank of captain or above, as well as how many are online and how many of those online are captains or above.
* `/verified*` Returns a list of all members of your set guild and who in your server is verified as them.