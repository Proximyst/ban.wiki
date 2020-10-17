The plugin configuration can be found in `plugins/ban/config.conf`.
Here you define your database credentials, as well as optionally customising
every message of the plugin.

## Default configuration

```hocon
messages {
	applications {
		# Message shown to the player when they are banned with a reason.
		banReason="<yellow>You have been banned by <gold><punisherName></gold><gold><duration></gold>\n<gold><reason>"
		# Message shown to the player when they are banned without a reason.
		banReasonless="<yellow>You have been banned by <gold><punisherName></gold><gold><duration>."
		# Message shown to the player when they are kicked with a reason.
		kickReason="<yellow>You have been kicked by <gold><punisherName></gold>\n<gold><reason>"
		# Message shown to the player when they are kicked without a reason.
		kickReasonless="<yellow>You have been kicked by <gold><punisherName></gold>."
		# Message shown to the player when they are muted with a reason.
		muteReason="<yellow>You have been muted by <gold><punisherName></gold> <gold><duration></gold>\n<gold><reason>"
		# Message shown to the player when they are muted without a reason.
		muteReasonless="<yellow>You have been muted by <gold><punisherName></gold>."
	}
	broadcasts {
		# A player has been banned with a reason.
		banReason="<yellow><gold><targetName></gold> has been banned<gold><duration></gold> for: <gold><reason>"
		# A player has been banned without a reason.
		banReasonless="<yellow><gold><targetName></gold> has been banned<gold><duration></gold>."
		# A player has been kicked with a reason.
		kickReason="<yellow><gold><targetName></gold> has been kicked for: <gold><reason>"
		# A player has been kicked without reason.
		kickReasonless="<yellow><gold><targetName></gold> has been kicked."
		# A player has been muted with a reason.
		muteReason="<yellow><gold><targetName></gold> has been muted<gold><duration></gold> for: <gold><reason>"
		# A player has been muted without reason.
		muteReasonless="<yellow><gold><targetName></gold> has been muted <gold><duration></gold>."
		# A player has been unbanned.
		unban="<yellow><gold><targetName></gold> has been unbanned by <gold><punisherName></gold>."
		# A player has been unmuted.
		unmute="<yellow><gold><targetName></gold> has been unmuted by <gold><punisherName></gold>."
		# A player has been warned with a reason.
		warnReason="<yellow><gold><targetName></gold> has been warned for: <gold><reason>"
		# A player has been warned without reason.
		warnReasonless="<yellow><gold><targetName></gold> has been warned."
	}
	commands {
		# Feedback for when the ban command is ran.
		banFeedback="<yellow>Issuing a ban on <gold><targetName></gold>..."
		# A single entry in the history.
		historyEntry="<blue><bold>H</bold> > <yellow><punisherName> <punishmentVerb><duration> (<expiry>): <reason>"
		# Feedback for when the history command is ran.
		historyFeedback="<yellow>Fetching history on <gold><targetName></gold>..."
		# The header of the history shown.
		historyHeader="<yellow>Found <gold><amount></gold> punishment(s) for <gold><targetName></gold>."
		# Feedback for when the kick command is ran.
		kickFeedback="<yellow>Issuing a kick on <gold><targetName></gold>..."
		# Feedback for when the mute command is ran.
		muteFeedback="<yellow>Issuing a mute on <gold><targetName></gold>..."
		# Feedback for when the unban command is ran.
		unbanFeedback="<yellow>Issuing an unban on <gold><targetName></gold>..."
		# Feedback for when the unmute command is ran.
		unmuteFeedback="<yellow>Issuing an unmute on <gold><targetName></gold>..."
	}
	errors {
		# The target player has no active ban.
		noBan="<red><gold><targetName></gold> has no active bans."
		# The target player has no active mute.
		noMute="<red><gold><targetName></gold> has no active mutes."
	}
	formatting {
		# The past tense verb for banning.
		banVerb=banned
		# The format for punishments with durations.
		durationFormat=" for <duration>"
		# The name of an expiry for when it has already been lifted.
		isLifted=lifted
		# The past tense verb for kicking.
		kickVerb=kicked
		# The past tense verb for muting.
		muteVerb=muted
		# The word used in an expiration for when it will never expire.
		never=never
		# The past tense verb for noting.
		noteVerb=noted
		# The word used in the duration for when someone has been permanently punished.
		permanently=" permanently"
		# The past tense verb for warning.
		warnVerb=warned
	}
}
sql {
	# The JDBC URI to connect to the SQL server with.
	jdbcUri="jdbc:mysql://localhost:3306/ban"
	# The max connections to have open in the pool.
	maxConnections=10
	# The password to use for the SQL server.
	password=""
	# The username for the SQL server.
	username=root
}
version=XYZ # DO NOT TOUCH THIS WHATSOEVER
```

## Text configuration

You can freely configure the messages of the plugin. Check
[the MiniMessage wiki](https://docs.adventure.kyori.net/minimessage.html#format)
for information on the formatting. Any message containing a space should be
wrapped with quotation marks: `""`.

## SQL Configuration

### jdbcUri

The jdbcUri contains the URI that ban uses to connect to your database.

The URI contains the address and port of your server, as well as the database name.

Format: `jdbc:mysql://DATABASEADDRESS:PORT/DATABASENAME`.
The `mysql` part does not need to be changed for MariaDB.

Unless you know what you are doing, only change the parts written in CAPS.


The values you can change are:

* `DATABASEADDRESS`: The hostname of your database. This can be anything from a
  domain name (e.g. `incendo.org`), to a Docker container name (e.g. `bansql`),
  or even an IP address (e.g. `123.1.2.3`).
* `PORT`: The port on which your database listens for incoming connections. 
  For MySQL and MariaDB, 3306 is the default port.
* `DATABASENAME`: The name of your database.

### maxConnections
This setting defines how many connections to the database ban can open
simultaneously. You rarely have to change this value.
