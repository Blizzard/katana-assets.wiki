```cpp
void postCreateAsset(AssetTransaction* txn, const std::string& assetType,
              const StringMap& assetFields, const StringMap& args,
              std::string& assetId)
```

* @param txn Handle to transaction object.  If null, asset/directory creation is done immediately.
* @param assetType Type of Katana asset to create (e.g. katana scene, image, shadow, etc)
* @param assetFields GroupAttribute representing asset fields for asset to create (same as getAssetFields output).
* @param args Additional args used to specify more details (may differ based on assetType).  Examples include
    "versionUp", which is a boolean determining whether to version up an existing asset.
* @param assetId Set to the asset id created (or that will be created on transaction commit).

Complete a created version after writing.

Builds an asset ID using the fields provided and runs post-publish
operations for an asset of a given asset type. This is the final step
of publishing. The fields passed to this function are constructed using
the asset ID returned by the first publishing step (see
createAssetAndPath()).

Returns "None" for if this step fails (for example when an asset ID
cannot be constructed). Otherwise the return value will be the string
used to reference the saved data. For example, when publishing a live
group, the source parameter will be set to whatever this returns.

The actual asset creation can be deferred until the transaction
completes if it is provided, but this should still return the
expected asset id.

The assetType is the type of Katana asset to create
(e.g. katana scene, image, shadow, etc)

The fields argument represents asset fields for asset to create
(same as getAssetFields output).

Additional args are used to specify more details (may differ based
on assetType). Examples include "versionUp", which is a boolean
determining whether to version up an existing asset or "colorspace" if
the assetId is of the type "image" (in which if this is provided it
should be seen as an Attribute to be associated with the asset)

Args:
txn (object) : Transaction object from createTransaction
assetType (str) : Type of asset, like "image", "shadow", or "katana scene"
fields (dict) : String fields as used by buildAssetId
args (dict) : Additional controls, not necessarily string values

Returns:
(str) asset id for the created id
