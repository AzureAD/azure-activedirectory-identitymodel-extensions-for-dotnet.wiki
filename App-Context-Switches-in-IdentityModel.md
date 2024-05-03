If you need to opt out of a new feature in Wilson 7x, you can utilize one of the App Context Switches listed below (if it exists).

What is an [App Context Switch](https://learn.microsoft.com/en-us/dotnet/api/system.appcontext.setswitch?view=net-8.0#remarks)?

# Identity Model 7x

## SkipAuthenticationTagLengthValidation

Before April 2024, Identity Model did not validate authentication tag length. This allowed for issues like [#2201](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/issues/2201) or [#1641](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/issues/1641), where one could append characters to the end of a token and still validate the token. While this was not a security issue, it was technically more correct to ensure that the authentication tag length is as expected based on the given algorithm. 

See [IDX10625](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/wiki/IDX10625) for more details.

# Identity Model 6x

## UnsafeRelaxHmacKeySizeValidation

Previous to May 2023, Identity Model did not validate the key size when creating a JsonWebToken. The key size must be greater than the size of what the hash algorithm returns. For example, HS256 requires 256 bits, HS384 requires 384 bits, HS512 requires 512 bits. When the SymmetricKey is smaller than the required size, IdentityModel will throw an ArgumentOutOfRangeException. 

In Identity Model 7x, a breaking change was announced, and this context switch was removed. 

See [IDX10720](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/wiki/IDX10720) for more details.