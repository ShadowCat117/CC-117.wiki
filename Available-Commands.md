CC-117 features 3 types of commands, those being Information, Management and Verification commands.
Most Information commands work with no setup, but some do require setup which is acomplished with the Management commands. Both Verification commands do require setup.

Commands marked with a `*` will require the admin role, or a role above it in the hierarchy, to run.

Any command inputs that are guild or player identifiers are case insensitive, however if it fails then try again with a case sensitive input.

# Information Commands
* `/activehours` Takes in 1 input which is a guild identifier (name or prefix) and will return the average number of online players in that guild at each hour and the average number of players who are the guild rank of captain or above at each hour. By default this is displayed in the UTC timezone and sorted by activity (most to least active hour) but you can change the timezone and sort to be time (00:00 - 23:00). This preference will be saved next time you run the command.
* `/bannedplayers` Lists the players who have been added to your guilds ban list.
* `/checkfordemotions*` Using the set promotion requirements, this command will determine who in your guild is not eligible for their current rank. It will take into account any exempt players if added.
* `/checkforinactivity*` Using the inactivity thresholds set, this command will determine who in your guild is eligible to be kicked for inactivity. It will take into account any custom inactivity thresholds set.