# API Module Documentation

## Overview

This module provides a wrapper around various API endpoints, facilitating interaction with the backend. Each method corresponds to an API endpoint and uses the fetch API to perform HTTP requests.

This version is fully compatible with the CRCON v10 API, ensuring all current features and endpoints are supported.

## Constructor

### `constructor(baseURL, config = {})`

#### **Parameters**

- **`baseURL`** (string): The base URL of the API.
- **`config`** (object, optional): Configuration options for the API instance.
  - **`token`** (string, optional): A bearer token for authentication. If set, this token will be used for all API calls.

## Methods

### **Admin Management**

#### `async get_admin_groups()`
Fetches the list of admin groups.

**Returns:** `Promise<any>`

---

#### `async get_admin_ids()`
Fetches the list of admin IDs.

**Returns:** `Promise<any>`

---

#### `async get_admin_pings_discord_webhooks_config()`
Fetches the configuration for admin ping Discord webhooks.

**Returns:** `Promise<any>`

---

#### `async add_admin({ player_id, role, description } = {})`
Adds a new admin.

**Parameters:**
- `player_id` (string, optional): The player ID of the new admin.
- `role` (string, optional): The role to assign to the new admin.
- `description` (string, optional): A description for the new admin.

**Returns:** `Promise<any>`

---

#### `async remove_admin({ player_id } = {})`
Removes an admin by player ID.

**Parameters:**
- `player_id` (string, optional): The player ID of the admin to be removed.

**Returns:** `Promise<any>`

---

### **Audit Logs**

#### `async get_audit_logs()`
Fetches the audit logs.

**Returns:** `Promise<any>`

---

#### `async get_audit_logs_autocomplete()`
Fetches autocomplete suggestions for audit logs.

**Returns:** `Promise<any>`

---

#### `async get_historical_logs({ player_name, player_id, action, limit, from_, till, time_sort, exact_player_match, exact_action, server_filter } = {})`
Fetches historical logs based on filters.

**Parameters:**
- Various filters for customizing the log search.

**Returns:** `Promise<any>`

---

#### `async get_historical_logs_csv()`
Downloads historical logs as a CSV file.

**Returns:** `Promise<any>`

---

### **Auto Moderation**

#### `async get_auto_broadcasts_config()`
Fetches the configuration for auto broadcasts.

**Returns:** `Promise<any>`

---

#### `async get_auto_mod_level_config()`
Fetches the auto moderation level configuration.

**Returns:** `Promise<any>`

---

#### `async get_auto_mod_no_leader_config()`
Fetches the auto moderation no leader configuration.

**Returns:** `Promise<any>`

---

#### `async get_auto_mod_seeding_config()`
Fetches the auto moderation seeding configuration.

**Returns:** `Promise<any>`

---

#### `async get_auto_mod_solo_tank_config()`
Fetches the auto moderation solo tank configuration.

**Returns:** `Promise<any>`

---

#### `async get_auto_settings()`
Fetches the current auto settings.

**Returns:** `Promise<any>`

---

#### `async get_autobalance_enabled()`
Fetches the current status of auto balance.

**Returns:** `Promise<any>`

---

#### `async get_autobalance_threshold()`
Fetches the auto balance threshold.

**Returns:** `Promise<any>`

---

#### `async set_auto_mod_level_config({ by, config, reset_to_default, kwargs } = {})`
Sets the auto moderation level configuration.

**Parameters:**
- `by` (string, optional): The user making the change.
- `config` (object, optional): The configuration to be applied.
- `reset_to_default` (boolean, optional): Reset the configuration to default.
- `kwargs` (object, optional): Additional arguments.

**Returns:** `Promise<any>`

---

#### `async set_auto_mod_no_leader_config({ by, config, reset_to_default, kwargs } = {})`
Sets the auto moderation no leader configuration.

**Parameters:**
- `by` (string, optional): The user making the change.
- `config` (object, optional): The configuration to be applied.
- `reset_to_default` (boolean, optional): Reset the configuration to default.
- `kwargs` (object, optional): Additional arguments.

**Returns:** `Promise<any>`

---

#### `async set_auto_mod_seeding_config({ by, user_config, reset_to_default, kwargs } = {})`
Sets the auto moderation seeding configuration.

**Parameters:**
- `by` (string, optional): The user making the change.
- `user_config` (object, optional): The user-defined configuration.
- `reset_to_default` (boolean, optional): Reset the configuration to default.
- `kwargs` (object, optional): Additional arguments.

**Returns:** `Promise<any>`

---

#### `async set_auto_mod_solo_tank_config({ by, config, reset_to_default, kwargs } = {})`
Sets the auto moderation solo tank configuration.

**Parameters:**
- `by` (string, optional): The user making the change.
- `config` (object, optional): The configuration to be applied.
- `reset_to_default` (boolean, optional): Reset the configuration to default.
- `kwargs` (object, optional): Additional arguments.

**Returns:** `Promise<any>`

---

#### `async set_autobalance_enabled({ value } = {})`
Enables or disables auto balance.

**Parameters:**
- `value` (boolean, optional): The new status of auto balance.

**Returns:** `Promise<any>`

---

#### `async set_autobalance_threshold({ max_diff } = {})`
Sets the auto balance threshold.

**Parameters:**
- `max_diff` (number, optional): The maximum difference allowed.

**Returns:** `Promise<any>`

---

### **Bans & Blacklists**

#### `async get_ban({ player_id } = {})`
Fetches ban information for a specific player.

**Parameters:**
- `player_id` (string, optional): The ID of the player to fetch ban info for.

**Returns:** `Promise<any>`

---

#### `async get_bans()`
Fetches the list of all bans.

**Returns:** `Promise<any>`

---

#### `async get_blacklist({ blacklist_id } = {})`
Fetches blacklist information for a specific ID.

**Parameters:**
- `blacklist_id` (string, optional): The ID of the blacklist to fetch.

**Returns:** `Promise<any>`

---

#### `async get_blacklist_records({ player_id, reason, blacklist_id, exclude_expired, page_size, page } = {})`
Fetches blacklist records based on filters.

**Parameters:**
- Various filters for customizing the search.

**Returns:** `Promise<any>`

---

#### `async get_blacklists()`
Fetches the list of all blacklists.

**Returns:** `Promise<any>`

---

#### `async temp_ban({ player_name, player_id, duration_hours, reason, by } = {})`
Issues a temporary ban.

**Parameters:**
- `player_name` (string, optional): The name of the player to ban.
- `player_id` (string, optional): The ID of the player to ban.
- `duration_hours` (number, optional): The duration of the ban in hours.
- `reason` (string, optional): The reason for the ban.
- `by` (string, optional): The name of the admin issuing the ban.

**Returns:** `Promise<any>`

---

#### `async perma_ban({ player_name, player_id, reason, by } = {})`
Issues a permanent ban.

**Parameters:**
- `player_name` (string, optional): The name of the player to ban.
- `player_id` (string, optional): The ID of the player to ban.
- `reason` (string, optional): The reason for the ban.
- `by` (string, optional): The name of the admin issuing the ban.

**Returns:** `Promise<any>`

---

#### `async remove_temp_ban({ player_id } = {})`
Removes a temporary ban by player ID.

**Parameters:**
- `player_id` (string, optional): The ID of the player to unban.

**Returns:** `Promise<any>`

---

#### `async remove_perma_ban({ player_id } = {})`
Removes a permanent ban by player ID.

**Parameters:**
- `player_id` (string, optional): The ID of the player to unban.

**Returns:** `Promise<any>`

---

#### `async unban({ player_id } = {})`
Unbans a player by player ID.

**Parameters:**
- `player_id` (string, optional): The ID of the player to unban.

**Returns:** `Promise<any>`

---

#### `async unblacklist_player({ player_id } = {})`
Removes a player from the blacklist.

**Parameters:**
- `player_id` (string, optional): The ID of the player to remove from the blacklist.

**Returns:** `Promise<any>`

---

### **Player Management**

#### `async get_players()`
Fetches the list of all players.

**Returns:** `Promise<any>`

---

#### `async get_player_info({ player_name, can_fail } = {})`
Fetches information about a specific player.

**Parameters:**
- `player_name` (string, optional): The name of the player.
- `can_fail` (boolean, optional): Indicates if the request can fail.

**Returns:** `Promise<any>`

---

#### `async get_detailed_player_info({ player_name } = {})`
Fetches detailed information about a specific player.

**Parameters:**
- `player_name` (string, optional): The name of the player to fetch details for.

**Returns:** `Promise<any>`

---

#### `async get_detailed_players()`
Fetches detailed information about all players.

**Returns:** `Promise<any>`

---

#### `async flag_player({ player_id, flag, player_name, comment } = {})`
Flags a player with a specific label.

**Parameters:**
- `player_id` (string, optional): The player ID to flag.
- `flag` (string, optional): The flag to assign.
- `player_name` (string, optional): The player name (optional if player_id is provided).
- `comment` (string, optional): A comment related to the flagging.

**Returns:** `Promise<any>`

---

#### `async kick({ player_name, reason, by, player_id } = {})`
Kicks a player from the game.

**Parameters:**
- `player_name` (string, optional): The name of the player to kick.
- `reason` (string, optional): The reason for the kick.
- `by` (string, optional): The name of the admin issuing the kick.
- `player_id` (string, optional): The ID of the player to kick.

**Returns:** `Promise<any>`

---

#### `async message_player({ player_name, player_id, message, by, save_message } = {})`
Sends a message to a player.

**Parameters:**
- `player_name` (string, optional): The name of the player to message.
- `player_id` (string, optional): The ID of the player to message.
- `message` (string, optional): The message content.
- `by` (string, optional): The name of the admin sending the message.
- `save_message` (boolean, optional): Whether to save the message.

**Returns:** `Promise<any>`

---

#### `async post_player_comment({ player_id, comment, by } = {})`
Posts a comment for a player.

**Parameters:**
- `player_id` (string, optional): The ID of the player to comment on.
- `comment` (string, optional): The content of the comment.
- `by` (string, optional): The name of the admin posting the comment.

**Returns:** `Promise<any>`

---

#### `async punish({ player_name, reason, by } = {})`
Punishes a player.

**Parameters:**
- `player_name` (string, optional): The name of the player to punish.
- `reason` (string, optional): The reason for the punishment.
- `by` (string, optional): The name of the admin issuing the punishment.

**Returns:** `Promise<any>`

---

#### `async switch_player_now({ player_name } = {})`
Immediately switches a player to another team.

**Parameters:**
- `player_name` (string, optional): The name of the player to switch.

**Returns:** `Promise<any>`

---

#### `async switch_player_on_death({ player_name, by } = {})`
Switches a player to another team upon their death.

**Parameters:**
- `player_name` (string, optional): The name of the player to switch.
- `by` (string, optional): The name of the admin issuing the switch.

**Returns:** `Promise<any>`

---

#### `async watch_player({ player_id, reason, by, player_name } = {})`
Adds a player to the watchlist.

**Parameters:**
- `player_id` (string, optional): The ID of the player to watch.
- `reason` (string, optional): The reason for watching.
- `by` (string, optional): The name of the admin issuing the watch.
- `player_name` (string, optional): The name of the player to watch.

**Returns:** `Promise<any>`

---

#### `async unwatch_player({ player_id } = {})`
Removes a player from the watchlist.

**Parameters:**
- `player_id` (string, optional): The ID of the player to unwatch.

**Returns:** `Promise<any>`

---

### **VIP Management**

#### `async get_vip_ids()`
Fetches the list of VIP IDs.

**Returns:** `Promise<any>`

---

#### `async get_expired_vip_config()`
Fetches the configuration for expired VIPs.

**Returns:** `Promise<any>`

---

#### `async get_real_vip_config()`
Fetches the real VIP configuration.

**Returns:** `Promise<any>`

---

#### `async get_vip_slots_num()`
Fetches the number of VIP slots.

**Returns:** `Promise<any>`

---

#### `async get_vips_count()`
Fetches the total count of VIPs.

**Returns:** `Promise<any>`

---

#### `async add_vip({ player_id, description, expiration } = {})`
Adds a new VIP.

**Parameters:**
- `player_id` (string, optional): The player ID to be added as VIP.
- `description` (string, optional): A description for the VIP.
- `expiration` (string, optional): The expiration date for the VIP status.

**Returns:** `Promise<any>`

---

#### `async remove_vip({ player_id } = {})`
Removes a VIP by player ID.

**Parameters:**
- `player_id` (string, optional): The player ID of the VIP to be removed.

**Returns:** `Promise<any>`

---

#### `async upload_vips()`
Uploads VIP configurations to the server.

**Returns:** `Promise<any>`

---

#### `async upload_vips_result()`
Fetches the result of the VIP upload.

**Returns:** `Promise<any>`

---

#### `async download_vips()`
Downloads VIP configurations from the server.

**Returns:** `Promise<any>`

---

### **Server Settings**

#### `async get_server_settings()`
Fetches the server settings.

**Returns:** `Promise<any>`

---

#### `async set_server_name({ name } = {})`
Sets the server name.

**Parameters:**
- `name` (string, optional): The new name of the server.

**Returns:** `Promise<any>`

---

#### `async set_map({ map_name } = {})`
Sets the current map to the specified map name.

**Parameters:**
- `map_name` (string, optional): The name of the map to set.

**Returns:** `Promise<any>`

---

#### `async set_map_shuffle_enabled({ enabled } = {})`
Enables or disables map shuffle.

**Parameters:**
- `enabled` (boolean, optional): The status of map shuffle.

**Returns:** `Promise<any>`

---

#### `async set_team_switch_cooldown({ minutes } = {})`
Sets the cooldown time for team switches.

**Parameters:**
- `minutes` (number, optional): The cooldown time in minutes.

**Returns:** `Promise<any>`

---

#### `async set_max_ping_autokick({ max_ms } = {})`
Sets the maximum ping threshold for autokick.

**Parameters:**
- `max_ms` (number, optional): The maximum ping in milliseconds.

**Returns:** `Promise<any>`

---

### **Miscellaneous**

#### `async get_connection_info()`
Fetches the connection information of the server.

**Returns:** `Promise<any>`

---

#### `async clear_cache()`
Clears the server cache.

**Returns:** `Promise<any>`

---

#### `async reconnect_gameserver()`
Reconnects the game server.

**Returns:** `Promise<any>`

---

#### `async run_raw_command()`
Executes a raw command on the server.

**Returns:** `Promise<any>`

---