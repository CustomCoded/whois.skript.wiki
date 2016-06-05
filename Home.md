command /whois <player>:
	description: Get player information about a player based on player name or nickname.
	permission:Core.whois
	trigger:
		message "&7&l▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪"
		message " &8- &bUsername&7: &f&o%arg 1%"
		message " &8- &bNick&7: &a%arg 1's display name%"
		message " &8- &bUUID&7: &a%UUid of argument 1%"
		message " &8- &bHealth&7: &a%health of arg 1%&8/&a%max health of arg 1%"
		message " &8- &bHunger&7: &a%arg 1's hunger%&8/&a10"
		message " &8- &bExp&7: &a%arg 1's level progress% (Level %arg 1's level%)"
		message " &8- &bLocation&7: &a%arg 1's location% in %arg 1's world%"
		message " &8- &bMoney&7: &a%arg 1's money%"
		message " &8- &bIP Adress&7: &a%arg 1's IP%"
		message " &8- &bLocation&7: &a%location of player%"
		message " &8- &bGamemode&7: &a%arg 1's gamemode%"
		if arg 1 is op:
			message " &8- &bOP&7: &atrue"
		else if arg 1 is not op:
			message " &8- &bOP&7: &c&lFalse"
#		message " &8- &bFly mode&7: &f" # I haven't found a good way to do this without Skript+
		if {essentials.%argument 1%.afk} is "false":
			message " &8- &bAFK&7: &c&lFalse"
		else:
			message " &8- &bAFK&7: &atrue"
		if {essentials.jail.%argument 1%} is not "false":
			message " &8- &bJailed&7: &atrue"
		else:
			message " &8- &bJailed: &c&lFalse"
		if {essentials.%argument 1%.mute} is not "false":
			message " &8- &bMuted&7: &atrue"
		else:
			message " &8- &bMuted&7: &c&lFalse"
			message "&7&l▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪"