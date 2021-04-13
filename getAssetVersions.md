```cpp
void getAssetVersions(const std::string& assetId, StringVector& ret)
```

* @param assetId The asset who's versions we want
* @param ret The string vector of available versions

Return the versions and tags of this asset.

This is used by the Importomatic, to allow users to choose an
asset version in the Importomatic versions column
and by the CastingSheet plug-in.

Args:
assetId (str) : String to evaluate

Returns:
((str)) Tuple of version numbers as strings
