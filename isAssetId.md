```cpp
bool isAssetId(const std::string& str)
```

* @param str The string to test.
* @return True if the string is valid asset id syntax.

True if input string represents a valid asset id.

Should parse the input string to determine whether it is a valid asset id.
Should not attempt to determine whether the asset actually exists in the
asset database.

Be aware even if this returns False, other calls like resolveAsset
will still be called. Other calls like getAssetIdForScope and
getUniqueScenegraphLocationFromAssetId won't be called
(or at least, called less)

Args:
value (str) : String to evaluate

Returns:
(bool) The string is an asset id
