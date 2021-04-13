```cpp
void getAssetAttributes(const std::string& assetId, const std::string& scope,
        StringMap& returnAttrs)
```

* @param assetId Asset for which to return metadata.
* @param scope Optional string specifying scope for metadata lookup, such as "name" or "version".
* @param returnAttrs Fill with key/value strings representing metadata attributes.


Get metadata associated with an asset.

The assetId can also be a scoped item in the asset hierarchy.

An asset can optionally have attributes where additional metadata is
stored, such as comments, or information about the type of asset.

Katana does not rely on particular attributes to exist, but it
presumes that there is a mechanism in place for this additional
data to be read from and written to.

This differs from the above "asset fields" which are the fields that
uniquely define the asset itself. This metadata may include fields
such as asset creator, creation time, etc.

The scope is an optional string specifying scope for metadata lookup,
such as "name" or "version".

Note:  It is fine to leave this method unimplemented if your asset
management system has no use for it.

The casting sheet example plug-in uses this method and Python
expressions have access to an assetAttr built-in method that
retrieves asset attribute information.

Args:
assetId (str) : String to evaluate
scope (str) : scope for lookup

Returns:
(str)




parameter expression,
assetAttr(assetId, attrName, default=None)
    Returns metadata associated with an asset.
    Under the hood, this function calls the current asset plug-in’s getAssetAttributes() method.
