```cpp
void  resolvePath(const std::string& str, const int frame, std::string& ret)
```

* @param str Input path string to resolve.
* @param frame Frame number to resolve file sequences with.
* @param ret Set to resolved path string.

Resolve environment variables and frame references in a path.

First resolve env vars in input path string, then resolve asset ids,
and finally file sequences. File sequence will most likely be resolved
using default file sequence plugin from host. This is a good
candidate for some base functionality on the plugin side.

resolvePath() is called in place of resolveAsset() whenever time is
a significant factor in asset resolution.

resolvePath() is used extensively for resolving procedural arguments
in render plug-ins. It is used by the Material and RiProcedural
resolvers, and the Look File Manager. It can be accessed in
Attribute Scripts via the AssetResolve() function in an
Attribute Script Util module.

Resolves the asset ID and inserts the specified frame using the
currently selected FileSequence plug-in.

During rendering this function gets destroyed by calling with about
every string in the scenegrah. Lua expressions, empty strings, wierd
identifiers all go through this function looking for the asset to
resolve and frame number to be replaced.

There is no `isAssetId` call before

Args:
assetId (str) : String to evaluate
frame (int) : Current frame number

Returns:
(str) Substituded ids with file paths


        # If nid is an element of 'katanascene' then auto resolve
        # the best version number. This is needed because Katana
        # will call getAssetIdForScope and then try to load that
        # directly, for the recent files menu.
        # Otherwise, we normally do not want auto version resolution

Must return original string if there is no assetid to resolve

Be careful of scenegraph locations that tend to look like file paths.
Perhaps ignoring any string prefixed with /root/
(If trying to normalize file paths for windows and linux)

May want to invoke the registered file sequence plugin?
            fileSequencePlugin = AssetAPI.GetDefaultFileSequencePlugin()
            if fileSequencePlugin:
                if fileSequencePlugin.isFileSequence(resolvedAsset):
                    # Get the FileSequence object and resolve the sequence with
                    # the frame passed to this function.
                    fileSequence = fileSequencePlugin.getFileSequence(resolvedAsset)
                    resolvedAsset = fileSequence.getResolvedPath(frame)
                    resolvedAsset = bfd.path.toUnix(resolvedAsset)


parameter expression,
resolvePath(path, frame, default=None)
    Returns the resolved asset string for the given asset id, with environment variables and file sequences resolved.
    Under the hood, this function calls the current asset plug-in’s resolvePath() method.
