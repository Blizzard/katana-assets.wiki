```cpp
void  resolveAllAssets(const std::string& str, std::string& ret)
```

* @param str Input string to resolve.
* @param ret Set to resolved asset string.

Convert multiple asset id into a file path.

Convert a string with potentially multiple asset ids and modify
them in place with file paths.

This is used to convert file paths for reading and writing files
in the asset system.

This is used by
* Python expressions using assetResolve() that takes a whitespace
separated list of ids
* String parameters method called getFileSequenceValue()
* ImageWrite node postScripts. An ImageWrite node can execute post scripts
commands. The Asset IDs in these commands are automatically expanded.

Args:
text (str) : String to evaluate

Returns:
(str) Substituded ids with file paths



parameter expression,
resolveAsset(assetId, default=None)
    Returns the resolved asset string for the given asset id
    Under the hood, this function calls the current asset plug-in’s resolveAllAssets() method.
