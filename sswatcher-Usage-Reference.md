The sswatcher commands take the following format:

    sswatcher <command> [arguments]

You can optionally prefix each command with two hyphens ("--") for clarity. For example, to see statistics:

    sswatcher --stat


## Commands

Here is a list of all supported commands. Please note that all commands are currently subject to change.

- `status`  
   Shows the current status of ssserver and sswatcherd, the sswatcher daemon

- `stat`  
   Shows current usage data

- `add <port> <password> [datacap]`  
   Adds `port` with `password` to Shadowsocks. Optionally, you can specify `datacap` in bytes for this user.

- `update <port> <password> [datacap]`  
   Behaves the same as `add`. Exists for semantic purposes.

- `update_limit <port> <datacap>`  
   Updates the `datacap` (bytes) for user at `port`. The specified port has to be maintained by sswatcher.

- `update_limit_all <datacap>`  
   Updates the `datacap` for all users.

- `reset_usage <port>`  
   Resets the usage statistics for user at `port` to 0.

- `reset_usage_all`  
   Resets all users' usage statistics to 0.

- `remove <port>`  
   Removes the `port` from Shadowsocks, and delete from sswatcher.

- `load`  
   Loads sswatcher configuration from standard input.

- `load_file <filename>`  
   Loads sswatcher configuration file at `filename`.

- `export_file <file>`  
   Exports sswatcher configuration and statistics to `file`.

- `default_datacap`
   Prints the default data cap in bytes.

- `set_default_datacap <datacap>`  
   Sets the default datacap to `datacap` (bytes).

- `version`  
   Prints sswatcher version.


The following instructions **requires** superuser privilege:

- `start [user <run_as_user>] `  
   Starts Shadowsocks server `ssserver` and sswatcher daemon `sswatcherd`. If `run_as_user` is specified, `sswatcherd` will drop privileges to run_as_user after it is started.

- `stop`
- `restart`