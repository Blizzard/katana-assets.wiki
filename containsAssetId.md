```cpp
bool containsAssetId(
    const std::string& str
)
```

This is similar to ['isAssetId'](isAssetId) but should check if an assetId
appears anywhere in the string.

This should only check that a properly formatted assetId exists in the string.
It should not do any lookups to ensure the assetId exists.

String parameters define a `getFileSequenceValue` method that will call this
before calling ['resolveAllAssets'](resolveAllAssets) if this returns true.
