## Overview
This module provides a wrapper around various API endpoints, facilitating interaction with the backend. Each method corresponds to an API endpoint and uses the fetch API to perform HTTP requests.

## Constructor
`constructor(baseURL)`

## **Parameters**

- `baseURL` (string): The base URL of the API.
- `config` (object, optional): Configuration options for the API instance.
  - `token` (string, optional): A bearer token for authentication. If set, this token will be used for all API calls.

## Methods

### asyncUploadVips()

 Initiates an asynchronous upload of VIPs.

**Returns:** Promise<any>

---


### asyncUploadVipsResult()

 Retrieves the result of the asynchronous VIP upload.

**Returns:** Promise<any>

---


### blacklistPlayer()

 Blacklists a player.

**Returns:** Promise<any>

---


### clearCache()

 Clears the cache.

**Returns:** Promise<any>

---


### dateScoreboard()

 Retrieves the date scoreboard.

**Returns:** Promise<any>

---


### describeAdminPingsDiscordWebhooksConfig()

 Describes the admin pings Discord webhooks configuration.

**Returns:** Promise<any>

---


### describeAuditDiscordWebhooksConfig()

 Describes the audit Discord webhooks configuration.

**Returns:** Promise<any>

---


### describeAutoBroadcastsConfig()

 Describes the auto broadcasts configuration.

**Returns:** Promise<any>

---


### describeAutoModLevelConfig()

 Describes the auto mod level configuration.

**Returns:** Promise<any>

---


### describeAutoModNoLeaderConfig()

 Describes the auto mod no leader configuration.

**Returns:** Promise<any>

---


### describeAutoModSeedingConfig()

 Describes the auto mod seeding configuration.

**Returns:** Promise<any>

---


### describeAutoModSoloTankConfig()

 Describes the auto mod solo tank configuration.

**Returns:** Promise<any>

---


### describeCameraDiscordWebhooksConfig()

 Describes the camera Discord webhooks configuration.

**Returns:** Promise<any>

---


### describeCameraNotificationConfig()

 Describes the camera notification configuration.

**Returns:** Promise<any>

---


### describeChatCommandsConfig()

 Describes the chat commands configuration.

**Returns:** Promise<any>

---


### describeChatDiscordWebhooksConfig()

 Describes the chat Discord webhooks configuration.

**Returns:** Promise<any>

---


### describeExpiredVipConfig()

 Describes the expired VIP configuration.

**Returns:** Promise<any>

---


### describeKillsDiscordWebhooksConfig()

 Describes the kills Discord webhooks configuration.

**Returns:** Promise<any>

---


### describeLogLineWebhookConfig()

 Describes the log line webhook configuration.

**Returns:** Promise<any>

---


### describeLogStreamConfig()

 Describes the log stream configuration.

**Returns:** Promise<any>

---


### describeNameKickConfig()

 Describes the name kick configuration.

**Returns:** Promise<any>

---


### describeRconConnectionSettingsConfig()

 Describes the RCON connection settings configuration.

**Returns:** Promise<any>

---


### describeRconServerSettingsConfig()

 Describes the RCON server settings configuration.

**Returns:** Promise<any>

---


### describeRealVipConfig()

 Describes the real VIP configuration.

**Returns:** Promise<any>

---


### describeScorebotConfig()

 Describes the scorebot configuration.

**Returns:** Promise<any>

---


### describeServerNameChangeConfig()

 Describes the server name change configuration.

**Returns:** Promise<any>

---


### describeStandardBroadcastMessages()

 Describes the standard broadcast messages.

**Returns:** Promise<any>

---


### describeStandardPunishmentsMessages()

 Describes the standard punishments messages.

**Returns:** Promise<any>

---


### describeStandardWelcomeMessages()

 Describes the standard welcome messages.

**Returns:** Promise<any>

---


### describeSteamConfig()

 Describes the Steam configuration.

**Returns:** Promise<any>

---


### describeTkBanOnConnectConfig()

 Describes the TK ban on connect configuration.

**Returns:** Promise<any>

---


### describeVacGameBansConfig()

 Describes the VAC game bans configuration.

**Returns:** Promise<any>

---


### describeVotekickAutotoggleConfig()

 Describes the votekick autotoggle configuration.

**Returns:** Promise<any>

---


### describeVotemapConfig()

 Describes the votemap configuration.

**Returns:** Promise<any>

---


### describeWatchlistDiscordWebhooksConfig()

 Describes the watchlist Discord webhooks configuration.

**Returns:** Promise<any>

---


### doAddAdmin(steam_id_64, role, name)

 Adds an admin.

**Parameters:**
- `steam_id_64` (*string*): The Steam ID.
- `role` (*string*): The role of the admin.
- `name` (*string*): The name of the admin.
**Returns:** Promise<any>

---


### doAddMapToRotation(map_name, after_map_name = null, after_map_name_number = null)

 Adds a map to the rotation.

**Parameters:**

- `map_name` (*string*): The name of the map.
- `after_map_name` (*string*, optional): The name of the map after which to add the new map.
- `after_map_name_number` (*int*, optional): The number of the map after which to add the new map.

**Returns:** Promise<any>

---


### doAddMapToWhitelist()

 Adds a map to the whitelist.

**Returns:** Promise<any>

---



### doAddMapsToRotation(maps)

 Adds multiple maps to the rotation.

**Parameters:**

- `maps` (*array*): An array of map names.

**Returns:** Promise<any>

---


### doAddMapsToWhitelist()


 Adds multiple maps to the whitelist.


**Returns:** Promise<any>

---


### doAddVip(name, steam_id_64, expiration)

 Adds a VIP.

**Parameters:**

- `name` (*string*): The name of the VIP.
- `steam_id_64` (*string*): The Steam ID of the VIP.
- `expiration` (*string*): The expiration date of the VIP status.

**Returns:** Promise<any>

---


### doBanProfanities(profanities)

 Bans a list of profanities.

**Parameters:**

- `profanities` (*array*): An array of profanities to ban.

**Returns:** Promise<any>

---


### doKick(player, reason, by, steam_id_64 = null)

 Kicks a player.

**Parameters:**

- `player` (*string*): The player to kick.
- `reason` (*string*): The reason for kicking.
- `by` (*string*): The admin initiating the kick.
- `steam_id_64` (*string*, optional): The Steam ID of the player.

**Returns:** Promise<any>

---


### doMessagePlayer(player = null, steam_id_64 = null, message, by, save_message = false)

 Sends a message to a player.

**Parameters:**

- `player` (*string*, optional): The player to message.
- `steam_id_64` (*string*, optional): The Steam ID of the player.
- `message` (*string*): The message to send.
- `by` (string): The admin sending the message.
- `save_message` (*boolean*, optional): Whether to save the message.

**Returns:** Promise<any>

---


### doPermaBan(player = null, steam_id_64 = null, reason, by)

 Permanently bans a player.

**Parameters:**

- `player` (*string*, optional): The player to ban.
- `steam_id_64` (*string*, optional): The Steam ID of the player.
- `reason` (*string*): The reason for the ban.
- `by` (*string*): The admin initiating the ban.

**Returns:** Promise<any>

---


### doPunish(player, reason, by)

 Punishes a player.

**Parameters:**

- `player` (*string*): The player to punish.
- `reason` (*string*): The reason for the punishment.
- `by` (*string*): The admin initiating the punishment.

**Returns:** Promise<any>

---


### doReconnectGameserver()

 Reconnects the game server.

**Returns:** Promise<any>

---


### doRemoveAdmin(steam_id_64)

 Removes an admin.

**Parameters:**

- `steam_id_64` (*string*): The Steam ID of the admin to remove.

**Returns:** Promise<any>

---


### doRemoveAllVips()

 Removes all VIPs.

**Returns:** Promise<any>

---


### doRemoveMapFromRotation(map_name, map_number = null)

 Removes a map from the rotation.

**Parameters:**

- `map_name` (*string*): The name of the map.
- `map_number` (*int*, optional): The number of the map.

**Returns:** Promise<any>

---


### doRemoveMapFromWhitelist()

 Removes a map from the whitelist.

**Returns:** Promise<any>

---


### doRemoveMapsFromRotation(maps)

 Removes multiple maps from the rotation.

**Parameters:**

- `maps` (*array*): An array of map names.

**Returns:** Promise<any>

---


### doRemoveMapsFromWhitelist()

 Removes multiple maps from the whitelist.

**Returns:** Promise<any>

---


### doRemovePermaBan(ban_log)

 Removes a permanent ban.

**Parameters:**

- `ban_log` (*string*): The log of the ban to remove.

**Returns:** Promise<any>

---


### doRemoveTempBan(ban_log = null, steam_id_64 = null)

 Removes a temporary ban.

**Parameters:**

- `ban_log` (*string*, optional): The log of the ban to remove.
- `steam_id_64` (*string*, optional): The Steam ID of the player.

**Returns:** Promise<any>

---


### doRemoveVip(steam_id_64)

 Removes a VIP.

**Parameters:**

- `steam_id_64` (*string*): The Steam ID of the VIP to remove.

**Returns:** Promise<any>

---


### doResetMapWhitelist()

 Resets the map whitelist.

**Returns:** Promise<any>

---


### doResetVotekickThreshold()

 Resets the votekick threshold.

**Returns:** Promise<any>

---


### doSaveSetting(name, value)

 Saves a setting.

**Parameters:**

- `name` (*string*): The name of the setting.
- `value` (*any*): The value of the setting.

**Returns:** Promise<any>

---


### doService()

 Performs a service action.

**Returns:** Promise<any>

---


### doSetMapWhitelist()

 Sets the map whitelist.

**Returns:** Promise<any>

---


### doSwitchPlayerNow(player, by)

 Switches a player immediately.

**Parameters:**

- `player` (*string*): The player to switch.
- `by` (*string*): The admin initiating the switch.

**Returns:** Promise<any>

---


### doSwitchPlayerOnDeath(player, by)

 Switches a player on death.

**Parameters:**

- `player` (*string*): The player to switch.
- `by` (*string*): The admin initiating the switch.

**Returns:** Promise<any>

---


### doTempBan(player = null, steam_id_64 = null, duration_hours = 2, reason = '', by = '')

 Temporarily bans a player.

**Parameters:**

- `player` (*string*, optional): The player to ban.
- `steam_id_64` (*string*, optional): The Steam ID of the player.
- `duration_hours` (*int*, optional): The duration of the ban in hours.
- `reason` (*string*, optional): The reason for the ban.
- `by` (*string*, optional): The admin initiating the ban.

**Returns:** Promise<any>

---


### doUnban(steam_id_64)

 Unbans a player.

**Parameters:**

- `steam_id_64` (*string*): The Steam ID of the player to unban.

**Returns:** Promise<any>

---


### doUnbanProfanities(profanities)

 Unbans a list of profanities.

**Parameters:**

- `profanities` (*array*): An array of profanities to unban.

**Returns:** Promise<any>

---


### doUnwatchPlayer()

 Unwatches a player.

**Returns:** Promise<any>

---


### doWatchPlayer()

 Watches a player.

**Returns:** Promise<any>

---


### downloadVips()

 Downloads the VIP list.

**Returns:** Promise<any>

---


### flagPlayer()

 Flags a player.

**Returns:** Promise<any>

---


### getAdminGroups()

 Retrieves the admin groups.

**Returns:** Promise<any>

---


### getAdminIds()

 Retrieves the admin IDs.

**Returns:** Promise<any>

---


### getAdminPingsDiscordWebhooksConfig()

 Retrieves the admin pings Discord webhooks configuration.

**Returns:** Promise<any>

---


### getAllDiscordWebhooksConfig()

 Retrieves all Discord webhooks configuration.

**Returns:** Promise<any>

---


### getAllStandardMessageConfig()

 Retrieves all standard message configurations.

**Returns:** Promise<any>

---


### getAuditDiscordWebhooksConfig()

 Retrieves the audit Discord webhooks configuration.

**Returns:** Promise<any>

---


### getAuditLogs()

 Retrieves the audit logs.

**Returns:** Promise<any>

---


### getAuditLogsAutocomplete()

 Retrieves autocomplete data for audit logs.

**Returns:** Promise<any>

---


### getAutoBroadcastsConfig()

 Retrieves the auto broadcasts configuration.

**Returns:** Promise<any>

---


### getAutoModLevelConfig()

 Retrieves the auto mod level configuration.

**Returns:** Promise<any>

---


### getAutoModNoLeaderConfig()

 Retrieves the auto mod no leader configuration.

**Returns:** Promise<any>

---


### getAutoModSeedingConfig()

 Retrieves the auto mod seeding configuration.

**Returns:** Promise<any>

---


### getAutoModSoloTankConfig()

 Retrieves the auto mod solo tank configuration.

**Returns:** Promise<any>

---


### getAutoSettings()

 Retrieves auto settings.

**Returns:** Promise<any>

---


### getAutobalanceEnabled()

 Retrieves the autobalance enabled status.

**Returns:** Promise<any>

---


### getAutobalanceThreshold()

 Retrieves the autobalance threshold.

**Returns:** Promise<any>

---


### getBan(steam_id_64)

 Retrieves bans for a specific Steam ID.

**Parameters:**

- `steam_id_64` (*string*): The Steam ID to check.

**Returns:** Promise<any>

---


### getBans()

 Retrieves all bans.

**Returns:** Promise<any>

---


### getBroadcastMessage()

 Retrieves the broadcast message.

**Returns:** Promise<any>

---


### getCameraDiscordWebhooksConfig()

 Retrieves the camera Discord webhooks configuration.

**Returns:** Promise<any>

---


### getCameraNotificationConfig()

 Retrieves the camera notification configuration.

**Returns:** Promise<any>

---


### getChatCommandsConfig()

 Retrieves the chat commands configuration.

**Returns:** Promise<any>

---


### getChatDiscordWebhooksConfig()

 Retrieves the chat Discord webhooks configuration.

**Returns:** Promise<any>

---


### getConnectionInfo()

 Retrieves connection information.

**Returns:** Promise<any>

---


### getCurrentMapSequence()

 Retrieves the current map sequence.

**Returns:** Promise<any>

---


### getDetailedPlayerInfo(player)

 Retrieves detailed information for a specific player.

**Parameters:**

- `player` (*string*): The player to get details for.

**Returns:** Promise<any>

---


### getDetailedPlayers()

 Retrieves detailed information for all players.

**Returns:** Promise<any>

---


### getExpiredVipConfig()

 Retrieves the expired VIP configuration.

**Returns:** Promise<any>

---


### getGamestate()

 Retrieves the current game state.

**Returns:** Promise<any>

---


### getHistoricalLogs()

 Retrieves historical logs.

**Returns:** Promise<any>

---


### getIdleAutokickTime()

 Retrieves the idle autokick time.

**Returns:** Promise<any>

---


### getIngameMods()

 Retrieves information about in-game moderators.

**Returns:** Promise<any>

---


### getKillsDiscordWebhooksConfig()

 Retrieves the kills Discord webhooks configuration.

**Returns:** Promise<any>

---


### getLiveGameStats()

 Retrieves live game statistics.

**Returns:** Promise<any>

---


### getLogLineWebhookConfig()

 Retrieves the log line webhook configuration.

**Returns:** Promise<any>

---


### getLogStreamConfig()

 Retrieves the log stream configuration.

**Returns:** Promise<any>

---


### getLogs(args, kwargs)

 Retrieves logs.

**Parameters:**

- `args` (*any*): Arguments for the log retrieval.
- `kwargs` (*any*): Keyword arguments for the log retrieval.

**Returns:** Promise<any>

---


### getMap()

 Retrieves the current map.

**Returns:** Promise<any>

---


### getMapHistory()

 Retrieves the map history.

**Returns:** Promise<any>

---


### getMapRotation()

 Retrieves the map rotation.

**Returns:** Promise<any>

---


### getMapScoreboard()

 Retrieves the map scoreboard.

**Returns:** Promise<any>

---


### getMapShuffleEnabled()

 Retrieves the map shuffle enabled status.

**Returns:** Promise<any>

---


### getMapWhitelist()

 Retrieves the map whitelist.

**Returns:** Promise<any>

---


### getMaps()

 Retrieves the list of maps.

**Returns:** Promise<any>

---


### getMaxPingAutokick()

 Retrieves the max ping autokick value.

**Returns:** Promise<any>

---


### getName()

 Retrieves the server name.

**Returns:** Promise<any>

---


### getNameKickConfig()

 Retrieves the name kick configuration.

**Returns:** Promise<any>

---


### getNextMap()

 Retrieves the next map in the rotation.

**Returns:** Promise<any>

---


### getOnlineConsoleAdmins()

 Retrieves the list of online console admins.

**Returns:** Promise<any>

---


### getOnlineMods()

 Retrieves the list of online moderators.

**Returns:** Promise<any>

---


### getOwnUserPermissions()

 Retrieves the permissions of the current user.

**Returns:** Promise<any>

---


### getPermaBans()

 Retrieves the list of permanent bans.

**Returns:** Promise<any>

---


### getPlayerComment()

 Retrieves comments about players.

**Returns:** Promise<any>

---


### getPlayerInfo(player, can_fail = false)

 Retrieves information about a specific player.

**Parameters:**

- `player` (*string*): The player to get information about.
- `can_fail` (*boolean*, optional): Whether the request can fail.

**Returns:** Promise<any>

---


### getPlayerMessages()

 Retrieves messages sent to players.

**Returns:** Promise<any>

---


### getPlayerIds(as_dict = false)

 Retrieves player IDs.

**Parameters:**

- `as_dict` (*boolean*, optional): Whether to return the result as a dictionary.

**Returns:** Promise<any>

---


### getPlayers()

 Retrieves the list of players.

**Returns:** Promise<any>

---


### getPlayersFast()

 Retrieves the list of players quickly.

**Returns:** Promise<any>

---


### getPreviousMap()

 Retrieves the previous map.

**Returns:** Promise<any>

---


### getProfanities()

 Retrieves the list of profanities.

**Returns:** Promise<any>

---


### getQueueLength()

 Retrieves the queue length.

**Returns:** Promise<any>

---


### getRconConnectionSettingsConfig()

 Retrieves the RCON connection settings configuration.

**Returns:** Promise<any>

---


### getRconServerSettingsConfig()

 Retrieves the RCON server settings configuration.

**Returns:** Promise<any>

---


### getRealVipConfig()

 Retrieves the real VIP configuration.

**Returns:** Promise<any>

---


### getRecentLogs()

 Retrieves recent logs.

**Returns:** Promise<any>

---


### getRoundTimeRemaining()

 Retrieves the remaining round time.

**Returns:** Promise<any>

---


### getScoreboardMaps()

 Retrieves the scoreboard maps.

**Returns:** Promise<any>

---


### getScorebotConfig()

 Retrieves the scorebot configuration.

**Returns:** Promise<any>

---


### getServerNameChangeConfig()

 Retrieves the server name change configuration.

**Returns:** Promise<any>

---


### getServerSettings()

 Retrieves the server settings.

**Returns:** Promise<any>

---


### getServerStats()

 Retrieves the server statistics.

**Returns:** Promise<any>

---


### getServices()

 Retrieves the services.

**Returns:** Promise<any>

---


### getSlots()

 Retrieves the server slots information.

**Returns:** Promise<any>

---


### getStandardBroadcastMessages()

 Retrieves the standard broadcast messages.

**Returns:** Promise<any>

---


### getStandardPunishmentsMessages()

 Retrieves the standard punishments messages.

**Returns:** Promise<any>

---


### getStandardWelcomeMessages()

 Retrieves the standard welcome messages.

**Returns:** Promise<any>

---


### getStatus()

 Retrieves the server status.

**Returns:** Promise<any>

---


### getSteamConfig()

 Retrieves the Steam configuration.

**Returns:** Promise<any>

---


### getStructuredLogs(since_min_ago, filter_action = null, filter_player = null)

 Retrieves structured logs.

**Parameters:**

- `since_min_ago` (*number*): The time since logs to retrieve.
- `filter_action` (*string*, optional): Filter by action.
- `filter_player` (*string*, optional): Filter by player.

**Returns:** Promise<any>

---


### getTeamObjectiveScores()

 Retrieves the team objective scores.

**Returns:** Promise<any>

---


### getTeamSwitchCooldown()

 Retrieves the team switch cooldown.

**Returns:** Promise<any>

---


### getTeamView()

 Retrieves the team view.

**Returns:** Promise<any>

---


### getTempBans()

 Retrieves the list of temporary bans.

**Returns:** Promise<any>

---


### getTkBanOnConnectConfig()

 Retrieves the TK ban on connect configuration.

**Returns:** Promise<any>

---


### getVacGameBansConfig()

 Retrieves the VAC game bans configuration.

**Returns:** Promise<any>

---


### getVersion()

 Retrieves the server version.

**Returns:** Promise<any>

---


### getVipIds()

 Retrieves the VIP IDs.

**Returns:** Promise<any>

---


### getVipSlotsNum()

 Retrieves the number of VIP slots.

**Returns:** Promise<any>

---


### getVipsCount()

 Retrieves the count of VIPs.

**Returns:** Promise<any>

---


### getVotekickAutotoggleConfig()

 Retrieves the votekick autotoggle configuration.

**Returns:** Promise<any>

---


### getVotekickEnabled()

 Retrieves the votekick enabled status.

**Returns:** Promise<any>

---


### getVotekickThreshold()

 Retrieves the votekick threshold.

**Returns:** Promise<any>

---


### getVotemapConfig()

 Retrieves the votemap configuration.

**Returns:** Promise<any>

---


### getVotemapStatus()

 Retrieves the votemap status.

**Returns:** Promise<any>

---


### getWatchlistDiscordWebhooksConfig()

 Retrieves the watchlist Discord webhooks configuration.

**Returns:** Promise<any>

---


### getWelcomeMessage()

 Retrieves the welcome message.

**Returns:** Promise<any>

---


### isLoggedIn()

 Checks if the user is logged in.

**Returns:** Promise<any>

---


### liveScoreboard()

 Retrieves the live scoreboard.

**Returns:** Promise<any>

---


### login()

 Logs in the user.

**Returns:** Promise<any>

---


### logout()

 Logs out the user.

**Returns:** Promise<any>

---


### player()

 Retrieves player information.

**Returns:** Promise<any>

---


### playersHistory()

 Retrieves player history.

**Returns:** Promise<any>

---


### postPlayerComment()

 Posts a comment about a player.

**Returns:** Promise<any>

---


### publicInfo()

 Retrieves public information.

**Returns:** Promise<any>

---


### resetVotemapState()

 Resets the votemap state.

**Returns:** Promise<any>

---


### runRawCommand()

 Runs a raw command.

**Returns:** Promise<any>

---


### serverList()

 Retrieves the server list.

**Returns:** Promise<any>

---


### setAdminPingsDiscordWebhooksConfig()

 Sets the admin pings Discord webhooks configuration.

**Returns:** Promise<any>

---


### setAuditDiscordWebhooksConfig()

 Sets the audit Discord webhooks configuration.

**Returns:** Promise<any>

---


### setAutoBroadcastsConfig()

 Sets the auto broadcasts configuration.

**Returns:** Promise<any>

---


### setAutoModLevelConfig()

 Sets the auto mod level configuration.

**Returns:** Promise<any>

---


### setAutoModNoLeaderConfig()

 Sets the auto mod no leader configuration.

**Returns:** Promise<any>

---

### setAutoModSeedingConfig()

 Sets the auto mod seeding configuration.

**Returns:** Promise<any>

---


### setAutoModSoloTankConfig()

 Sets the auto mod solo tank configuration.

**Returns:** Promise<any>

---


### setAutoSettings()

 Sets auto settings.

**Returns:** Promise<any>

---


### setAutobalanceEnabled(bool_)

 Sets the autobalance enabled status.

**Parameters:**

- `bool_` (*boolean*): The status to set.

**Returns:** Promise<any>

---


### setAutobalanceThreshold(max_diff)

 Sets the autobalance threshold.

**Parameters:**

- `max_diff` (*number*): The maximum difference to set.

**Returns:** Promise<any>

---


### setBroadcast(msg, save = true)

 Sets a broadcast message.

**Parameters:**

- `msg` (*string*): The message to broadcast.
- `save` (*boolean*, optional): Whether to save the message.

**Returns:** Promise<any>

---


### setCameraDiscordWebhooksConfig()

 Sets the camera Discord webhooks configuration.

**Returns:** Promise<any>

---


### setCameraNotificationConfig()

 Sets the camera notification configuration.

**Returns:** Promise<any>

---


### setChatCommandsConfig()

 Sets the chat commands configuration.

**Returns:** Promise<any>

---


### setChatDiscordWebhooksConfig()

 Sets the chat Discord webhooks configuration.

**Returns:** Promise<any>

---


### setExpiredVipConfig()

 Sets the expired VIP configuration.

**Returns:** Promise<any>

---


### setIdleAutokickTime(minutes)

 Sets the idle autokick time.

**Parameters:**

- `minutes` (*number*): The number of minutes to set.

**Returns:** Promise<any>

---


### setKillsDiscordWebhooksConfig()

 Sets the kills Discord webhooks configuration.

**Returns:** Promise<any>

---


### setLogLineWebhookConfig()

 Sets the log line webhook configuration.

**Returns:** Promise<any>

---


### setLogStreamConfig()

 Sets the log stream configuration.

**Returns:** Promise<any>

---


### setMap(map_name)

 Sets the current map.

**Parameters:**

- `map_name` (*string*): The name of the map to set.

**Returns:** Promise<any>

---


### setMapShuffleEnabled(enabled)

 Sets the map shuffle enabled status.

**Parameters:**

- `enabled` (*boolean*): The status to set.

**Returns:** Promise<any>

---


### setMapRotation(rotation)

 Sets the map rotation.

**Parameters:**

- `rotation` (*array*): The new map rotation.

**Returns:** Promise<any>

---


### setMaxPingAutokick(max_ms)

 Sets the max ping autokick value.

**Parameters:**

- `max_ms` (*number*): The maximum ping in milliseconds.

**Returns:** Promise<any>

---


### setName()

 Sets the server name.

**Returns:** Promise<any>

---


### setNameKickConfig()

 Sets the name kick configuration.

**Returns:** Promise<any>

---


### setProfanities(profanities)

 Sets the list of profanities.

**Parameters:**

- `profanities` (*array*): The list of profanities to set.

**Returns:** Promise<any>

---


### setQueueLength(num)

 Sets the queue length.

**Parameters:**

- `num` (*number*): The number of players in the queue.

**Returns:** Promise<any>

---


### setRconConnectionSettingsConfig()

 Sets the RCON connection settings configuration.

**Returns:** Promise<any>

---


### setRconServerSettingsConfig()

 Sets the RCON server settings configuration.

**Returns:** Promise<any>

---


### setRealVipConfig()

 Sets the real VIP configuration.

**Returns:** Promise<any>

---


### setScorebotConfig()

 Sets the scorebot configuration.

**Returns:** Promise<any>

---


### setServerNameChangeConfig()

 Sets the server name change configuration.

**Returns:** Promise<any>

---


### setStandardBroadcastMessages()

 Sets the standard broadcast messages.

**Returns:** Promise<any>

---


### setStandardPunishmentsMessages()

 Sets the standard punishments messages.

**Returns:** Promise<any>

---


### setStandardWelcomeMessages()

 Sets the standard welcome messages.

**Returns:** Promise<any>

---


### setSteamConfig()

 Sets the Steam configuration.

**Returns:** Promise<any>

---


### setTeamSwitchCooldown(minutes)

 Sets the team switch cooldown.

**Parameters:**

- `minutes` (*number*): The number of minutes to set.

**Returns:** Promise<any>

---


### setTkBanOnConnectConfig()

 Sets the TK ban on connect configuration.

**Returns:** Promise<any>

---


### setVacGameBansConfig()

 Sets the VAC game bans configuration.

**Returns:** Promise<any>

---


### setVipSlotsNum(num)

 Sets the number of VIP slots.

**Parameters:**

- `num` (*number*): The number of VIP slots.

**Returns:** Promise<any>

---


### setVotekickAutotoggleConfig()

 Sets the votekick autotoggle configuration.

**Returns:** Promise<any>

---


### setVotekickEnabled(bool_)

 Sets the votekick enabled status.

**Parameters:**

- `bool_` (*boolean*): The status to set.

**Returns:** Promise<any>

---


### setVotekickThreshold(threshold_pairs)

 Sets the votekick threshold.

**Parameters:**

- `threshold_pairs` (*array*): The threshold pairs to set.

**Returns:** Promise<any>

---


### setVotemapConfig()

 Sets the votemap configuration.

**Returns:** Promise<any>

---


### setWatchlistDiscordWebhooksConfig()

 Sets the watchlist Discord webhooks configuration.

**Returns:** Promise<any>

---


### setWelcomeMessage(msg, save = true)

 Sets the welcome message.

**Parameters:**

- `msg` (*string*): The welcome message.
- `save` (*boolean*, optional): Whether to save the message.

**Returns:** Promise<any>

---


### unban()

 Unbans a player.

**Returns:** Promise<any>

---


### unblacklistPlayer()

 Unblacklists a player.

**Returns:** Promise<any>

---


### unflagPlayer()

 Unflags a player.

**Returns:** Promise<any>

---


### uploadVips()

 Uploads the VIP list.

**Returns:** Promise<any>

---


### validateAdminPingsDiscordWebhooksConfig()

 Validates the admin pings Discord webhooks configuration.

**Returns:** Promise<any>

---


### validateAuditDiscordWebhooksConfig()

 Validates the audit Discord webhooks configuration.

**Returns:** Promise<any>

---


### validateAutoBroadcastsConfig()

 Validates the auto broadcasts configuration.

**Returns:** Promise<any>

---


### validateAutoModLevelConfig()

 Validates the auto mod level configuration.

**Returns:** Promise<any>

---


### validateAutoModNoLeaderConfig()

 Validates the auto mod no leader configuration.

**Returns:** Promise<any>

---


### validateAutoModSeedingConfig()

 Validates the auto mod seeding configuration.

**Returns:** Promise<any>

---


### validateAutoModSoloTankConfig()

 Validates the auto mod solo tank configuration.

**Returns:** Promise<any>

---


### validateCameraDiscordWebhooksConfig()

 Validates the camera Discord webhooks configuration.

**Returns:** Promise<any>

---


### validateCameraNotificationConfig()

 Validates the camera notification configuration.

**Returns:** Promise<any>

---


### validateChatCommandsConfig()

 Validates the chat commands configuration.

**Returns:** Promise<any>

---


### validateChatDiscordWebhooksConfig()

 Validates the chat Discord webhooks configuration.

**Returns:** Promise<any>

---


### validateExpiredVipConfig()

 Validates the expired VIP configuration.

**Returns:** Promise<any>

---


### validateKillsDiscordWebhooksConfig()

 Validates the kills Discord webhooks configuration.

**Returns:** Promise<any>

---


### validateLogLineWebhookConfig()

 Validates the log line webhook configuration.

**Returns:** Promise<any>

---


### validateLogStreamConfig()

 Validates the log stream configuration.

**Returns:** Promise<any>

---


### validateNameKickConfig()

 Validates the name kick configuration.

**Returns:** Promise<any>

---


### validateRconConnectionSettingsConfig()

 Validates the RCON connection settings configuration.

**Returns:** Promise<any>

---


### validateRconServerSettingsConfig()

 Validates the RCON server settings configuration.

**Returns:** Promise<any>

---


### validateRealVipConfig()

 Validates the real VIP configuration.

**Returns:** Promise<any>

---


### validateScorebotConfig()

 Validates the scorebot configuration.

**Returns:** Promise<any>

---


### validateServerNameChangeConfig()

 Validates the server name change configuration.

**Returns:** Promise<any>

---


### validateStandardBroadcastMessages()

 Validates the standard broadcast messages.

**Returns:** Promise<any>

---


### validateStandardPunishmentsMessages()

 Validates the standard punishments messages.

**Returns:** Promise<any>

---


### validateStandardWelcomeMessages()

 Validates the standard welcome messages.

**Returns:** Promise<any>

---


### validateSteamConfig()

 Validates the Steam configuration.

**Returns:** Promise<any>

---


### validateTkBanOnConnectConfig()

 Validates the TK ban on connect configuration.

**Returns:** Promise<any>

---


### validateVacGameBansConfig()

 Validates the VAC game bans configuration.

**Returns:** Promise<any>

---


### validateVotekickAutotoggleConfig()

 Validates the votekick autotoggle configuration.

**Returns:** Promise<any>

---


### validateVotemapConfig()

 Validates the votemap configuration.

**Returns:** Promise<any>

---


### validateWatchlistDiscordWebhooksConfig()

 Validates the watchlist Discord webhooks configuration.

**Returns:** Promise<any>
