If you need to opt out of a new feature in Wilson 7x, you can utilize one of the App Context Switches listed below (if it exists).

What is an [App Context Switch](https://learn.microsoft.com/en-us/dotnet/api/system.appcontext.setswitch?view=net-8.0#remarks)?

# Identity Model 8x
IdentityModel 8x currently does not have any context switches.

# Identity Model 7x

## SkipAuthenticationTagLengthValidation

Before April 2024, Identity Model did not validate authentication tag length. This allowed for issues like [#2201](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/issues/2201) or [#1641](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/issues/1641), where one could append characters to the end of a token and still validate the token. While this was not a security issue, it was technically more correct to ensure that the authentication tag length is as expected based on the given algorithm. 

In Identity Model 8x, a breaking change was announced, and this context switch was removed.

See [IDX10625](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/wiki/IDX10625) for more details.

## UseShortNameForRsaOaepKey

To enhance interoperability in our assemblies, we’ve implemented a context switch that maps the JWE header ‘alg’ attribute to “RSA-OAEP” instead of "http://www.w3.org/2001/04/xmlenc#rsa-oaep" when creating a new JwtSecurityToken. This aligns with the registered "JSON Web Signature and Encryption Algorithms" at [IANA](https://www.iana.org/assignments/jose/jose.xhtml), as described in topic 4.1.1 of [RFC7516](https://datatracker.ietf.org/doc/html/rfc7516#page-12). This switch resolves issue [#2089](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/issues/2089) and will be available on our next release after June 2024.

In Identity Model 8x, a breaking change was announced, and this context switch was removed.

See this [PR](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/pull/2578/files) for usage details.

# Identity Model 6x

## UnsafeRelaxHmacKeySizeValidation

Previous to May 2023, Identity Model did not validate the key size when creating a JsonWebToken. The key size must be greater than the size of what the hash algorithm returns. For example, HS256 requires 256 bits, HS384 requires 384 bits, HS512 requires 512 bits. When the SymmetricKey is smaller than the required size, IdentityModel will throw an ArgumentOutOfRangeException. 

In Identity Model 7x, a breaking change was announced, and this context switch was removed. 

See [IDX10720](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/wiki/IDX10720) for more details.