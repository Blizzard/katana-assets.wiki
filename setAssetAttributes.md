```cpp
void  setAssetAttributes(const std::string& assetId, const std::string& scope,
        const StringMap& attrs)
```

* @param assetId Asset for which to set metadata.
* @param scope Optional string specifying scope for metadata lookup, such as "name" or "version".
* @param attrs String map containing key/value strings representing metadata attributes.

---


"""Set metadata associated with an asset.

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

This is not used by anything in the Katana codebase. It is entirely
up to the users to make use of this function.

Args:
assetId (str) : String to evaluate
scope (str) : scope for assignment

Returns:
(str)
