## Overview
This module provides a wrapper around various API endpoints, facilitating interaction with the backend. Each method corresponds to an API endpoint and uses the fetch API to perform HTTP requests.

This version is fully compatible with the CRCON v10 API, ensuring all current features and endpoints are supported.

## Constructor
`constructor(baseURL, config = {})`

## **Parameters**

- `baseURL` (string): The base URL of the API.
- `config` (object, optional): Configuration options for the API instance.
  - `token` (string, optional): A bearer token for authentication. If set, this token will be used for all API calls.

## Methods

### async_upload_vips()

Initiates an asynchronous upload of VIPs.

**Returns:** Promise<any>

---

### async_upload_vips_result()

Retrieves the result of the asynchronous VIP upload.

**Returns:** Promise<any>

---

### blacklist_player()

Blacklists a player.

**Returns:** Promise<any>

---

### clear_cache()

Clears the cache.

**Returns:** Promise<any>

---

### get_date_scoreboard()

Retrieves the date scoreboard.

**Returns:** Promise<any>

---

### get_admin_pings_discord_webhooks_config()

Retrieves the admin pings Discord webhooks configuration.

**Returns:** Promise<any>

---

### get_audit_discord_webhooks_config()

Retrieves the audit Discord webhooks configuration.

**Returns:** Promise<any>

---

### get_auto_broadcasts_config()

Retrieves the auto broadcasts configuration.

**Returns:** Promise<any>

---

### get_auto_mod_level_config()

Retrieves the auto mod level configuration.

**Returns:** Promise<any>

---

### get_auto_mod_no_leader_config()

Retrieves the auto mod no leader configuration.

**Returns:** Promise<any>

---

### get_auto_mod_seeding_config()

Retrieves the auto mod seeding configuration.

**Returns:** Promise<any>

---

### get_auto_mod_solo_tank_config()

Retrieves the auto mod solo tank configuration.

**Returns:** Promise<any>

---

### get_camera_discord_webhooks_config()

Retrieves the camera Discord webhooks configuration.

**Returns:** Promise<any>

---

### get_camera_notification_config()

Retrieves the camera notification configuration.

**Returns:** Promise<any>

---

### get_chat_commands_config()

Retrieves the chat commands configuration.

**Returns:** Promise<any>

---

### get_chat_discord_webhooks_config()

Retrieves the chat Discord webhooks configuration.

**Returns:** Promise<any>

---

### get_expired_vip_config()

Retrieves the expired VIP configuration.

**Returns:** Promise<any>

---

### get_kills_discord_webhooks_config()

Retrieves the kills Discord webhooks configuration.

**Returns:** Promise<any>

---

### get_log_line_webhook_config()

Retrieves the log line webhook configuration.

**Returns:** Promise<any>

---

### get_log_stream_config()

Retrieves the log stream configuration.

**Returns:** Promise<any>

---

### get_name_kick_config()

Retrieves the name kick configuration.

**Returns:** Promise<any>

---

### get_rcon_connection_settings_config()

Retrieves the RCON connection settings configuration.

**Returns:** Promise<any>

---

### get_rcon_server_settings_config()

Retrieves the RCON server settings configuration.

**Returns:** Promise<any>

---

### get_real_vip_config()

Retrieves the real VIP configuration.

**Returns:** Promise<any>

---

### get_scorebot_config()

Retrieves the scorebot configuration.

**Returns:** Promise<any>

---

### get_server_name_change_config()

Retrieves the server name change configuration.

**Returns:** Promise<any>

---

### get_standard_broadcast_messages()

Retrieves the standard broadcast messages.

**Returns:** Promise<any>

---

### get_standard_punishments_messages()

Retrieves the standard punishments messages.

**Returns:** Promise<any>

---

### get_standard_welcome_messages()

Retrieves the standard welcome messages.

**Returns:** Promise<any>

---

### get_steam_config()

Retrieves the Steam configuration.

**Returns:** Promise<any>

---

### get_tk_ban_on_connect_config()

Retrieves the TK ban on connect configuration.

**Returns:** Promise<any>

---

### get_vac_game_bans_config()

Retrieves the VAC game bans configuration.

**Returns:** Promise<any>

---

### get_votekick_autotoggle_config()

Retrieves the votekick autotoggle configuration.

**Returns:** Promise<any>

---

### get_votemap_config()

Retrieves the votemap configuration.

**Returns:** Promise<any>

---

### get_watchlist_discord_webhooks_config()

Retrieves the watchlist Discord webhooks configuration.

**Returns:** Promise<any>

---

### add_admin(steam_id_64, role, name)

Adds an admin.

**Parameters:**
- `steam_id_64` (*string*): The Steam ID.
- `role` (*string*): The role of the admin.
- `name` (*string*): The name of the admin.

**Returns:** Promise<any>

---

### add_map_to_rotation(map_name, after_map_name = null, after_map_name_number = null)

Adds a map to the rotation.

**Parameters:**

- `map_name` (*string*): The name of the map.
- `after_map_name` (*string*, optional): The name of the map after which to add the new map.
- `after_map_name_number` (*int*, optional): The number of the map after which to add the new map.

**Returns:** Promise<any>

---

### add_map_to_whitelist(map_name)

Adds a map to the whitelist.

**Returns:** Promise<any>

---

### add_maps_to_rotation(maps)

Adds multiple maps to the rotation.

**Parameters:**

- `maps` (*array*): An array of map names.

**Returns:** Promise<any>

---

### add_maps_to_whitelist(maps)

Adds multiple maps to the whitelist.

**Returns:** Promise<any>

---

### add_vip(name, steam_id_64, expiration)

Adds a VIP.

**Parameters:**

- `name` (*string*): The name of the VIP.
- `steam_id_64` (*string*): The Steam ID of the VIP.
- `expiration` (*string*): The expiration date of the VIP status.

**Returns:** Promise<any>

---

### ban_profanities(profanities)

Bans a list of profanities.

**Parameters:**

- `profanities` (*array*): An array of profanities to ban.

**Returns:** Promise<any>

---

### kick_player(player, reason, by, steam_id_64 = null)

Kicks a player.

**Parameters:**

- `player` (*string*): The player to kick.
- `reason` (*string*): The reason for kicking.
- `by` (*string*): The admin initiating the kick.
- `steam_id_64` (*string*, optional): The Steam ID of the player.

**Returns:** Promise<any>

---

### message_player(player = null, steam_id_64 = null, message, by, save_message = false)

Sends a message to a player.

**Parameters:**

- `player` (*string*, optional): The player to message.
- `steam_id_64` (*string*, optional): The Steam ID of the player.
- `message` (*string*): The message to send.
- `by` (*string*): The admin sending the message.
- `save_message` (*boolean*, optional): Whether to save the message.

**Returns:** Promise<any>

---

### perma_ban_player(player = null, steam_id_64 = null, reason, by)

Permanently bans a player.

**Parameters:**

- `player` (*string*, optional): The player to ban.
- `steam_id_64` (*string*, optional): The Steam ID of the player.
- `reason` (*string*): The reason for the ban.
- `by` (*string*): The admin initiating the ban.

**Returns:** Promise<any>

---

### punish_player(player, reason, by)

Punishes a player.

**Parameters:**

- `player` (*string*): The player to punish.
- `reason` (*string*): The reason for the punishment.
- `by` (*string*): The admin initiating the punishment.

**Returns:** Promise<any>

---

### reconnect_gameserver()

Reconnects the game server.

**Returns:** Promise<any>

---

### remove_admin(steam_id_64)

Removes an admin.

**Parameters:**

- `steam_id_64` (*string*): The Steam ID of the admin to remove.

**Returns:** Promise<any>

---

### remove_all_vips()

Removes all VIPs.

**Returns:** Promise<any>

---

### remove_map_from_rotation(map_name, map_number = null)

Removes a map from the rotation.

**Parameters:**

- `map_name` (*string*): The name of the map.
- `map_number` (*int*, optional): The number of the map.

**Returns:** Promise<any>

---

### remove_map_from_whitelist(map_name)

Removes a map from the whitelist.

**Returns:** Promise<any>

---

### remove_maps_from_rotation(maps)

Removes multiple maps from the rotation.

**Parameters:**

- `maps` (*array*): An array of map names.

**Returns:** Promise<any>

---

### remove_maps_from_whitelist(maps)

Removes multiple maps from the whitelist.

**Returns:** Promise<any>

---

### remove_perma_ban(ban_log)

Removes a permanent ban.

**Parameters:**

- `ban_log` (*string*): The log of the ban to remove.

**Returns:** Promise<any>

---

### remove_temp_ban(ban_log = null, steam_id_64 = null)

Removes a temporary ban.

**Parameters:**

- `ban_log` (*string*, optional): The log of the ban to remove.
- `steam_id_64` (*string*, optional): The Steam ID of the player.

**Returns:** Promise<any>

---

### remove_vip(steam_id_64)

Removes a VIP.

**Parameters:**

- `steam_id_64` (*string*): The Steam ID of the VIP to remove.

**Returns:** Promise<any>

---

### reset_map_whitelist()

Resets the map whitelist.

**Returns:** Promise<any>

---

### reset_votekick_threshold()

Resets the votekick threshold.

**Returns:** Promise<any>

---

### save_setting(name, value)

Saves a setting.

**Parameters:**

- `name` (*string*): The name of the setting.
- `value` (*any*): The value of the setting.

**Returns:** Promise<any>

---

### perform_service_action()

Performs a service action.

**Returns:** Promise<any>

---

### set_map_whitelist(maps)

Sets the map whitelist.

**Returns:** Promise<any>

---

### switch_player_now(player, by)

Switches a player immediately.

**Parameters:**

- `player` (*string*): The player to switch.
- `by` (*string*): The admin initiating the switch.

**Returns:** Promise<any)

---

### switch_player_on_death(player, by)

Switches a player on death.

**Parameters:**

- `player` (*string*): The player to switch.
- `by` (*string*): The admin initiating the switch.

**Returns:** Promise<any)

---

### temp_ban_player(player = null, steam_id_64 = null, duration_hours = 2, reason = '', by = '')

Temporarily bans a player.

**Parameters:**

- `player` (*string*, optional): The player to ban.
- `steam_id_64` (*string*, optional): The Steam ID of the player.
- `duration_hours` (*int*, optional): The duration of the ban in hours.
- `reason` (*string*, optional): The reason for the ban.
- `by` (*string*, optional): The admin initiating the ban.

**Returns:** Promise<any)

---

### unban_player(steam_id_64)

Unbans a player.

**Parameters:**

- `steam_id_64` (*string*): The Steam ID of the player to unban.

**Returns:** Promise<any)

---

### unban_profanities(profanities)

Unbans a list of profanities.

**Parameters:**

- `profanities` (*array*): An array of profanities to unban.

**Returns:** Promise<any)

---

### unwatch_player(player)

Unwatches a player.

**Parameters:**

- `player` (*string*): The player to unwatch.

**Returns:** Promise<any)

---

### watch_player(player)

Watches a player.

**Parameters:**

- `player` (*string*): The player to watch.

**Returns:** Promise<any)

---

### download_vips()

Downloads the VIP list.

**Returns:** Promise<any)

---

### flag_player(player)

Flags a player.

**Parameters:**

- `player` (*string*): The player to flag.

**Returns:** Promise<any)

---

### get_admin_groups()

Retrieves the admin groups.

**Returns:** Promise<any)

---

### get_admin_ids()

Retrieves the admin IDs.

**Returns:** Promise<any)

---

### get_all_discord_webhooks_config()

Retrieves all Discord webhooks configuration.

**Returns:** Promise<any)

---

### get_all_standard_message_config()

Retrieves all standard message configurations.

**Returns:** Promise<any)

---

### get_audit_logs()

Retrieves the audit logs.

**Returns:** Promise<any)

---

### get_auto_settings()

Retrieves auto settings.

**Returns:** Promise<any)

---

### get_autobalance_enabled()

Retrieves the autobalance enabled status.

**Returns:** Promise<any)

---

### get_autobalance_threshold()

Retrieves the autobalance threshold.

**Returns:** Promise<any)

---

### get_bans()

Retrieves all bans.

**Returns:** Promise<any)

---

### get_broadcast_message()

Retrieves the broadcast message.

**Returns:** Promise<any)

---

### get_connection_info()

Retrieves connection information.

**Returns:** Promise<any)

---

### get_current_map_sequence()

Retrieves the current map sequence.

**Returns:** Promise<any)

---

### get_detailed_player_info(player)

Retrieves detailed information for a specific player.

**Parameters:**

- `player` (*string*): The player to get details for.

**Returns:** Promise<any)

---

### get_detailed_players()

Retrieves detailed information for all players.

**Returns:** Promise<any)

---

### get_gamestate()

Retrieves the current game state.

**Returns:** Promise<any)

---

### get_historical_logs()

Retrieves historical logs.

**Returns:** Promise<any)

---

### get_idle_autokick_time()

Retrieves the idle autokick time.

**Returns:** Promise<any)

---

### get_ingame_mods()

Retrieves information about in-game moderators.

**Returns:** Promise<any)

---

### get_live_game_stats()

Retrieves live game statistics.

**Returns:** Promise<any)

---

### get_logs(args, kwargs)

Retrieves logs.

**Parameters:**

- `args` (*any*): Arguments for the log retrieval.
- `kwargs` (*any*): Keyword arguments for the log retrieval.

**Returns:** Promise<any)

---

### get_map()

Retrieves the current map.

**Returns:** Promise<any)

---

### get_map_history()

Retrieves the map history.

**Returns:** Promise<any)

---

### get_map_rotation()

Retrieves the map rotation.

**Returns:** Promise<any)

---

### get_map_scoreboard()

Retrieves the map scoreboard.

**Returns:** Promise<any)

---

### get_map_shuffle_enabled()

Retrieves the map shuffle enabled status.

**Returns:** Promise<any)

---

### get_map_whitelist()

Retrieves the map whitelist.

**Returns:** Promise<any)

---

### get_maps()

Retrieves the list of maps.

**Returns:** Promise<any)

---

### get_max_ping_autokick()

Retrieves the max ping autokick value.

**Returns:** Promise<any)

---

### get_online_console_admins()

Retrieves the list of online console admins.

**Returns:** Promise<any)

---

### get_online_mods()

Retrieves the list of online moderators.

**Returns:** Promise<any)

---

### get_own_user_permissions()

Retrieves the permissions of the current user.

**Returns:** Promise<any)

---

### get_perma_bans()

Retrieves the list of permanent bans.

**Returns:** Promise<any)

---

### get_player_comment()

Retrieves comments about players.

**Returns:** Promise<any)

---

### get_player_info(player, can_fail = false)

Retrieves information about a specific player.

**Parameters:**

- `player` (*string*): The player to get information about.
- `can_fail` (*boolean*, optional): Whether the request can fail.

**Returns:** Promise<any)

---

### get_player_messages()

Retrieves messages sent to players.

**Returns:** Promise<any)

---

### get_player_ids(as_dict = false)

Retrieves player IDs.

**Parameters:**

- `as_dict` (*boolean*, optional): Whether to return the result as a dictionary.

**Returns:** Promise<any)

---

### get_players()

Retrieves the list of players.

**Returns:** Promise<any)

---

### get_previous_map()

Retrieves the previous map.

**Returns:** Promise<any)

---

### get_profanities()

Retrieves the list of profanities.

**Returns:** Promise<any)

---

### get_queue_length()

Retrieves the queue length.

**Returns:** Promise<any)

---

### get_recent_logs()

Retrieves recent logs.

**Returns:** Promise<any)

---

### get_round_time_remaining()

Retrieves the remaining round time.

**Returns:** Promise<any)

---

### get_scoreboard_maps()

Retrieves the scoreboard maps.

**Returns:** Promise<any)

---

### get_server_name()

Retrieves the server name.

**Returns:** Promise<any)

---

### get_server_settings()

Retrieves the server settings.

**Returns:** Promise<any)

---

### get_server_stats()

Retrieves the server statistics.

**Returns:** Promise<any)

---

### get_services()

Retrieves the services.

**Returns:** Promise<any)

---

### get_slots()

Retrieves the server slots information.

**Returns:** Promise<any)

---

### get_status()

Retrieves the server status.

**Returns:** Promise<any)

---

### get_structured_logs(since_min_ago, filter_action = null, filter_player = null)

Retrieves structured logs.

**Parameters:**

- `since_min_ago` (*number*): The time since logs to retrieve.
- `filter_action` (*string*, optional): Filter by action.
- `filter_player` (*string*, optional): Filter by player.

**Returns:** Promise<any)

---

### get_team_objective_scores()

Retrieves the team objective scores.

**Returns:** Promise<any)

---

### get_team_switch_cooldown()

Retrieves the team switch cooldown.

**Returns:** Promise<any)

---

### get_team_view()

Retrieves the team view.

**Returns:** Promise<any)

---

### get_temp_bans()

Retrieves the list of temporary bans.

**Returns:** Promise<any)

---

### get_version()

Retrieves the server version.

**Returns:** Promise<any)

---

### get_vip_ids()

Retrieves the VIP IDs.

**Returns:** Promise<any)

---

### get_vip_slots_num()

Retrieves the number of VIP slots.

**Returns:** Promise<any)

---

### get_vips_count()

Retrieves the count of VIPs.

**Returns:** Promise<any)

---

### get_votekick_autotoggle_config()

Retrieves the votekick autotoggle configuration.

**Returns:** Promise<any)

---

### get_votekick_enabled()

Retrieves the votekick enabled status.

**Returns:** Promise<any)

---

### get_votekick_threshold()

Retrieves the votekick threshold.

**Returns:** Promise<any)

---

### get_votemap_status()

Retrieves the votemap status.

**Returns:** Promise<any)

---

### get_welcome_message()

Retrieves the welcome message.

**Returns:** Promise<any)

---

### is_logged_in()

Checks if the user is logged in.

**Returns:** Promise<any)

---

### live_scoreboard()

Retrieves the live scoreboard.

**Returns:** Promise<any)

---

### login()

Logs in the user.

**Returns:** Promise<any)

---

### logout()

Logs out the user.

**Returns:** Promise<any)

---

### run_raw_command(command)

Runs a raw command.

**Parameters:**

- `command` (*string*): The raw command to execute.

**Returns:** Promise<any)

---

### server_list()

Retrieves the server list.

**Returns:** Promise<any)

---

### set_admin_pings_discord_webhooks_config(config)

Sets the admin pings Discord webhooks configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_audit_discord_webhooks_config(config)

Sets the audit Discord webhooks configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_auto_broadcasts_config(config)

Sets the auto broadcasts configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_auto_mod_level_config(config)

Sets the auto mod level configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_auto_mod_no_leader_config(config)

Sets the auto mod no leader configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_auto_mod_seeding_config(config)

Sets the auto mod seeding configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_auto_mod_solo_tank_config(config)

Sets the auto mod solo tank configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_autobalance_enabled(enabled)

Sets the autobalance enabled status.

**Parameters:**

- `enabled` (*boolean*): The status to set.

**Returns:** Promise<any)

---

### set_autobalance_threshold(max_diff)

Sets the autobalance threshold.

**Parameters:**

- `max_diff` (*number*): The maximum difference to set.

**Returns:** Promise<any)

---

### set_broadcast_message(msg, save = true)

Sets a broadcast message.

**Parameters:**

- `msg` (*string*): The message to broadcast.
- `save` (*boolean*, optional): Whether to save the message.

**Returns:** Promise<any)

---

### set_camera_discord_webhooks_config(config)

Sets the camera Discord webhooks configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_camera_notification_config(config)

Sets the camera notification configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_chat_commands_config(config)

Sets the chat commands configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_chat_discord_webhooks_config(config)

Sets the chat Discord webhooks configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_expired_vip_config(config)

Sets the expired VIP configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_idle_autokick_time(minutes)

Sets the idle autokick time.

**Parameters:**

- `minutes` (*number*): The number of minutes to set.

**Returns:** Promise<any)

---

### set_kills_discord_webhooks_config(config)

Sets the kills Discord webhooks configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_log_line_webhook_config(config)

Sets the log line webhook configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_log_stream_config(config)

Sets the log stream configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_map(map_name)

Sets the current map.

**Parameters:**

- `map_name` (*string*): The name of the map to set.

**Returns:** Promise<any)

---

### set_map_shuffle_enabled(enabled)

Sets the map shuffle enabled status.

**Parameters:**

- `enabled` (*boolean*): The status to set.

**Returns:** Promise<any)

---

### set_map_rotation(rotation)

Sets the map rotation.

**Parameters:**

- `rotation` (*array*): The new map rotation.

**Returns:** Promise<any)

---

### set_max_ping_autokick(max_ms)

Sets the max ping autokick value.

**Parameters:**

- `max_ms` (*number*): The maximum ping in milliseconds.

**Returns:** Promise<any)

---

### set_name(server_name)

Sets the server name.

**Parameters:**

- `server_name` (*string*): The new server name.

**Returns:** Promise<any)

---

### set_name_kick_config(config)

Sets the name kick configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_profanities(profanities)

Sets the list of profanities.

**Parameters:**

- `profanities` (*array*): The list of profanities to set.

**Returns:** Promise<any)

---

### set_queue_length(num)

Sets the queue length.

**Parameters:**

- `num` (*number*): The number of players in the queue.

**Returns:** Promise<any)

---

### set_rcon_connection_settings_config(config)

Sets the RCON connection settings configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_rcon_server_settings_config(config)

Sets the RCON server settings configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_real_vip_config(config)

Sets the real VIP configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_scorebot_config(config)

Sets the scorebot configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_server_name_change_config(config)

Sets the server name change configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_standard_broadcast_messages(config)

Sets the standard broadcast messages.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_standard_punishments_messages(config)

Sets the standard punishments messages.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_standard_welcome_messages(config)

Sets the standard welcome messages.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_steam_config(config)

Sets the Steam configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_team_switch_cooldown(minutes)

Sets the team switch cooldown.

**Parameters:**

- `minutes` (*number*): The number of minutes to set.

**Returns:** Promise<any)

---

### set_tk_ban_on_connect_config(config)

Sets the TK ban on connect configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_vac_game_bans_config(config)

Sets the VAC game bans configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_vip_slots_num(num)

Sets the number of VIP slots.

**Parameters:**

- `num` (*number*): The number of VIP slots.

**Returns:** Promise<any)

---

### set_votekick_autotoggle_config(config)

Sets the votekick autotoggle configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### set_votekick_enabled(enabled)

Sets the votekick enabled status.

**Parameters:**

- `enabled` (*boolean*): The status to set.

**Returns:** Promise<any)

---

### set_votekick_threshold(threshold_pairs)

Sets the votekick threshold.

**Parameters:**

- `threshold_pairs` (*array*): The threshold pairs to set.

**Returns:** Promise<any)

---

### set_votemap_config(config)

Sets the votemap configuration.

**Parameters:**

- `config` (*object*): The configuration object.

**Returns:** Promise<any)

---

### unban()

Unbans a player.

**Returns:** Promise<any)

---

### unblacklist_player()

Unblacklists a player.

**Returns:** Promise<any)

---

### unflag_player()

Unflags a player.

**Returns:** Promise<any)

---

### upload_vips()

Uploads the VIP list.

**Returns:** Promise<any)

---

### validate_admin_pings_discord_webhooks_config()

Validates the admin pings Discord webhooks configuration.

**Returns:** Promise<any)

---

### validate_audit_discord_webhooks_config()

Validates the audit Discord webhooks configuration.

**Returns:** Promise<any)

---

### validate_auto_broadcasts_config()

Validates the auto broadcasts configuration.

**Returns:** Promise<any)

---

### validate_auto_mod_level_config()

Validates the auto mod level configuration.

**Returns:** Promise<any)

---

### validate_auto_mod_no_leader_config()

Validates the auto mod no leader configuration.

**Returns:** Promise<any)

---

### validate_auto_mod_seeding_config()

Validates the auto mod seeding configuration.

**Returns:** Promise<any)

---

### validate_auto_mod_solo_tank_config()

Validates the auto mod solo tank configuration.

**Returns:** Promise<any)

---

### validate_camera_discord_webhooks_config()

Validates the camera Discord webhooks configuration.

**Returns:** Promise<any)

---

### validate_camera_notification_config()

Validates the camera notification configuration.

**Returns:** Promise<any)

---

### validate_chat_commands_config()

Validates the chat commands configuration.

**Returns:** Promise<any)

---

### validate_chat_discord_webhooks_config()

Validates the chat Discord webhooks configuration.

**Returns:** Promise<any)

---

### validate_expired_vip_config()

Validates the expired VIP configuration.

**Returns:** Promise<any)

---

### validate_kills_discord_webhooks_config()

Validates the kills Discord webhooks configuration.

**Returns:** Promise<any)

---

### validate_log_line_webhook_config()

Validates the log line webhook configuration.

**Returns:** Promise<any)

---

### validate_log_stream_config()

Validates the log stream configuration.

**Returns:** Promise<any)

---

### validate_name_kick_config()

Validates the name kick configuration.

**Returns:** Promise<any)

---

### validate_rcon_connection_settings_config()

Validates the RCON connection settings configuration.

**Returns:** Promise<any)

---

### validate_rcon_server_settings_config()

Validates the RCON server settings configuration.

**Returns:** Promise<any)

---

### validate_real_vip_config()

Validates the real VIP configuration.

**Returns:** Promise<any)

---

### validate_scorebot_config()

Validates the scorebot configuration.

**Returns:** Promise<any)

---

### validate_server_name_change_config()

Validates the server name change configuration.

**Returns:** Promise<any)

---

### validate_standard_broadcast_messages()

Validates the standard broadcast messages.

**Returns:** Promise<any)

---

### validate_standard_punishments_messages()

Validates the standard punishments messages.

**Returns:** Promise<any)

---

### validate_standard_welcome_messages()

Validates the standard welcome messages.

**Returns:** Promise<any)

---

### validate_steam_config()

Validates the Steam configuration.

**Returns:** Promise<any)

---

### validate_tk_ban_on_connect_config()

Validates the TK ban on connect configuration.

**Returns:** Promise<any)

---

### validate_vac_game_bans_config()

Validates the VAC game bans configuration.

**Returns:** Promise<any)

---

### validate_votekick_autotoggle_config()

Validates the votekick autotoggle configuration.

**Returns:** Promise<any)

---

### validate_votemap_config()

Validates the votemap configuration.

**Returns:** Promise<any)

---

### validate_watchlist_discord_webhooks_config()

Validates the watchlist Discord webhooks configuration.

**Returns:** Promise<any)
