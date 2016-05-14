The sswatcher commands take the following format:

    sswatcher <command> [arguments]

You can optionally prefix each command with two hyphens ("--") for clarity. For example, to see statistics:

    sswatcher --stat

To see how you can specify data limit in different units, see [[sswatcher Unit Convention|sswatcher-Unit-Convention]].


## Commands

Here is a list of all supported commands. Please note that all commands are currently subject to change.

- `status`  
   Shows the current status of ssserver and sswatcherd, the sswatcher daemon

- `stat`  
   Shows current usage data

- `add <port> <password> [datacap]`  
   Adds `port` with `password` to Shadowsocks. Optionally, you can specify `datacap` ([[in gigabytes by default|sswatcher-Unit-Convention]]) for this user.

- `update <port> <password> [datacap]`  
   Behaves the same as `add`. Exists for semantic purposes.

- `limit <port> <datacap>`  
   Updates the `datacap` for user at `port`. The specified port has to be maintained by sswatcher.

- `limit_all <datacap>`  
   Updates the `datacap` for all users.

- `reset <port>`  
   Resets the usage statistics for user at `port` to 0.

- `reset_all`  
   Resets all users' usage statistics to 0.

- `remove <port>`  
   Removes the `port` from Shadowsocks, and delete from sswatcher.

- `load`  
   Loads sswatcher configuration from standard input.

- `load <file_path>`  
   Loads sswatcher configuration file at `file_path`.

- `export <file_path>`  
   Exports sswatcher configuration and statistics to `file_path`.

- `export_users <file_path>`  
   Exports the sswatcher user list to `file_path`.

- `dlim` or `default_limit`  
   Prints the default data cap.

- `dlim <datacap>` or `default_limit <datacap>`  
   Sets the default datacap to `datacap`.

- `ver` or `version`  
   Prints sswatcher version.


The following instructions **requires** superuser privilege:

- `start [user <run_as_user>] [config <file_path>]`

   Starts Shadowsocks server `ssserver` and sswatcher daemon `sswatcherd`.

   - If `run_as_user` is specified, `sswatcherd` will drop privileges to run_as_user after it is started. Otherwise, `sswatcherd` will drop its privileges to the logged-in user.  
   - If `file_path` is specified, `sswatcher` will load `ssserver` with this config file.

- `stop`
- `restart`