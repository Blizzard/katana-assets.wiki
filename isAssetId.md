```cpp
bool isAssetId(
    const std::string& str
)
```

Determine if a string represents and assetId.

This should only check that the string is a properly formatted assetId. It
should not do any lookups to ensure the assetId exists. The
['resolveAsset'](resolveAsset) method is used to determine if an assetId
actually exists and how to convert to a path.

A string is not required to be a valid assetId to be passed to other methods
like ['getAssetAttributes'](getAssetAttributes) or
['resolveAsset'](resolveAsset). Those methods can still be called even if this
would have returned false.
