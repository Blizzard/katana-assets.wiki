```cpp
void getAssetDisplayName(const std::string& assetId, std::string& ret)
```

* @param assetId The asset for which the display name is required
* @param ret Return value with the display name.

Get a scenegraph name for the given asset id.

Produces a name for the given asset that can be used to represent
the asset in a scene graph location.

Is used to produce a short name for an asset. For example, a
name that can be used in the UI. This is used to set the loaded
scene name in the menu bar.

This is used by the Alembic Importomatic plug-in and
the LookFileManager.

Args:
assetId (str) : String to evaluate

Returns:
(str) A readable description of the asset
