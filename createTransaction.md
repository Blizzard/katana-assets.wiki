```cpp
AssetTransaction * createTransaction()
```

* @return Pointer to heap-allocated instance of derived AssetTransaction.  Caller owns
    returned instance.  If asset plugin does not support transactions, always return 0x0.


```cpp
    class FNASSET_API AssetTransaction
    {
    public:
      AssetTransaction() {/* Empty */}
      virtual ~AssetTransaction() {/* Empty */}

      /** @brief Cancel transaction.
       */
      virtual void cancel() = 0;

      /** @brief Commit transaction.
       */
      virtual bool commit() = 0;
    };
```


Create a transaction for rolling back a series of publishes.

Creates a transaction object that might be able to rollback a series of
actions performed by the plugin. This function can return None if the Asset
Management System does not support transactions.

It allows Katana to create assets in bulk. If createTransaction is
implemented to return a custom transaction object, then the object
must have commit and cancel methods that take no arguments. The commit
method should submit the operations accumulated in the transaction
to the Asset Repository. The cancel method should rollback the publish
operations accumulated in the transaction.

The transaction is passed by Katana to createAssetAndPath() and to
postCreateAsset(). An example of this is in the Render node.
The render and output nodes will create a separate transaction for
the "pre" and "post" create steps. These are usually triggered on
the output node itself with a "Pre-Render Publish Asset" and a
"Post-Render Publish Asset" command in the action menu. Both of these
have a "version up" variant.



The transaction is passed by Katana to createAssetAndPath() and to postCreateAsset(). An example of this is in the Render node.

Note:  For Python asset plug-ins, this method must be implemented but it may return None. In C++, this method may be implemented; where it is, it must return an asset transaction object.
