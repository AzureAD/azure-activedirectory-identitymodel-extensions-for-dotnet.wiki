## IDX10503: Signature validation failed

This exception message is generated in case when a token signature can not be verified by any of the provided keys. 
Described scenario may happen if data has been tampered with or if a corresponding key is not present.
***

In some cases, *IDX10503: Signature validation failed* error is caused by disposing a cryptographic object before it is actually used for signing or signature validation. That could happen by calling a *Dispose()* method explicitly or in case when a cryptographic object is created inside of an using block, and signing/validation is done outside of the using block.

When a cryptographic object is disposed, and later used, it *may* implicitly make up a random new key.   

**Solution:** A cryptographic object should not be disposed before it is used for signing or signature validation.

Noticed in issues: [#968](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/issues/968) and [#994](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/issues/994)

***
