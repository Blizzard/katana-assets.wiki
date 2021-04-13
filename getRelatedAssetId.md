```cpp
void  getRelatedAssetId(const std::string& assetId, const std::string& relation,
        std::string& ret)
```

* @param assetId Input asset id for which to find related asset.
* @param relation String representing relationship type.
* @param ret Set to related assed id (or empty string if no related asset is found).

Asset id that is related to input asset, given a relationship type.

A general function for getting related assets. An current example
in Katana is an "argsxml" asset defining the UI for a renderer
procedural asset.

Given an Asset ID and a string representing a relationship or
connection, returns another Asset ID. For example, with a shader
file that has an Args file getRelatedAssetId() can be used to get
the Asset ID of the Args file from the Asset ID of the shader.
The contexts listed in Asset Types and Contexts are passed to
getRelatedAssetId().

If getRelatedAssetId() returns either None, or an empty string, Katana
looks up the Args file in the default fashion, relative to the .so file location.

If getRelatedAssetId() returns anything other than None or an empty
string, Katana attempts to load the returned Asset ID. If, for any
reason, that Asset ID is not valid, Katana does not fall back to the
default behavior, but gives a load error.

Args:
assetId (str) : String to evaluate
relation (str) : Description of the relationship

Returns:
(str) Asset id or empty string
