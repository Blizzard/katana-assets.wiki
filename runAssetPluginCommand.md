```cpp
bool runAssetPluginCommand(const std::string &assetId, const std::string &command, const StringMap &commandArgs)
```

* @param  assetId Asset id the command will be run on.
* @param  command Name of the command to run.
* @param  commandArgs Key-string pair representing the command arguments.


---
Run an arbitrary command on the asset system.

When the function to run a custom asset plug-in command is called the
asset API plug-in uses the AMS to check if the command succeeds or
fails.

When a livegroup is opened for edit this will get the "acquireLock"
command sent to with the asset id (commandArgs will be empty).
When the node becomes unedited, deleted,  or Katana exits
the "releaseLock" command (again with no commandArgs).
Be aware that there can be multiple "releaseLock" commands.
Also know that saved scenes will not maintain live group edit state.
If False is returned for acquireLock, Katana will prompt the user
that they cannot edit the node. For releaseLock as False the same
prompt is shown, and the node remains editable.

Args:
assetId (str) : String to evaluate
command (str) : scope for asset id
commandArgs (dict) : Names arguments for the command

Returns:
(bool) Command successful
