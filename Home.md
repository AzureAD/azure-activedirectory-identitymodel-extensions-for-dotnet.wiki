# Welcome to Microsoft.IdentityModel Wiki

### Getting started

This repository, Identity Model Extensions contains the source code for 12 NuGet packages:

![image](https://user-images.githubusercontent.com/13203188/137563425-923b299c-ec3d-43b1-816f-7de81f5b6ec1.png)

NuGet package | Description | Reference doc
------------- | ----------- | -------------
[Microsoft.IdentityModel.Logging](https://www.nuget.org/packages/Microsoft.IdentityModel.Logging) | Includes Event Source based logging support | [api](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identitymodel.logging?view=azure-dotnet)
[Microsoft.IdentityModel.Protocols](https://www.nuget.org/packages/Microsoft.IdentityModel.Protocols) | Provides base protocol support for OpenIdConnect and WsFederation. | [api](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identitymodel.protocols?view=azure-dotnet)
[Microsoft.IdentityModel.Protocols.OpenIdConnect](https://www.nuget.org/packages/Microsoft.IdentityModel.Protocols.OpenIdConnect) | Includes types that provide support for OpenIdConnect protocol | [api](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identitymodel.protocols.openidconnect?view=azure-dotnet)
[Microsoft.IdentityModel.Protocols.WsFederation](https://www.nuget.org/packages/Microsoft.IdentityModel.Protocols.WsFederation) | Includes types that provide support for WsFederation protocol. | [api](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identitymodel.protocols.wsfederation?view=azure-dotnet)
[Microsoft.IdentityModel.Tokens](https://www.nuget.org/packages/Microsoft.IdentityModel.Tokens) |Includes types that provide support for SecurityTokens, Cryptographic operations: Signing, Verifying Signatures, Encryption. | [api](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identitymodel.tokens?view=azure-dotnet)
[Microsoft.IdentityModel.Tokens.Saml](https://www.nuget.org/packages/Microsoft.IdentityModel.Tokens.Saml) | Includes types that provide support for SamlTokens version 1 and 2. | [api](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identitymodel.tokens.saml?view=azure-dotnet)
[Microsoft.IdentityModel.Xml](https://www.nuget.org/packages/Microsoft.IdentityModel.Xml) | Includes types that provide support for Reading / Writing XML with Enveloped Signatures. | [api](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identitymodel.xml?view=azure-dotnet)
[System.IdentityModel.Tokens.Jwt](https://www.nuget.org/packages/System.IdentityModel.Tokens.Jwt) | Includes types that provide support for creating, serializing and [validating](ValidatingTokens) JSON Web Tokens. | [api](https://docs.microsoft.com/en-us/dotnet/api/system.identitymodel.tokens?view=netframework-4.7.2)
[Microsoft.IdentityModel.JsonWebTokens](https://www.nuget.org/packages/Microsoft.IdentityModel.JsonWebTokens) | Includes types that provide support for creating, serializing and [validating](ValidatingTokens) JSON Web Tokens. This is a newer, faster version of System.IdentityModel.Tokens.Jwt that has additional functionality.| 
[Microsoft.IdentityModel.KeyVaultExtensions](https://www.nuget.org/packages/Microsoft.IdentityModel.KeyVaultExtensions) | Includes types that provide support for signing and encrypting tokens with Azure Key Vault.| 
[Microsoft.IdentityModel.ManagedKeyVaultSecurityKey](https://www.nuget.org/packages/Microsoft.IdentityModel.ManagedKeyVaultSecurityKey) | Includes types that provide support for signing and encrypting tokens with Azure Key Vault for applications that are using Managed identities for Azure resources. |
[Microsoft.IdentityModel.Protocols.SignedHttpRequest](https://www.nuget.org/packages/Microsoft.IdentityModel.Protocols.SignedHttpRequest/) | Includes types that provide support for SignedHttpRequest (PoP) protocol. |
[Microsoft.IdentityModel.Validators](https://www.nuget.org/packages/Microsoft.IdentityModel.Validators/) | Includes types that helper methods for token specialized validation (for instance AAD issuer validation). |

### Samples

Sample | Illustrates | Description 
------ | -------- | -----------
[active-directory-dotnet-webapi-manual-jwt-validation](https://github.com/Azure-samples/active-directory-dotnet-webapi-manual-jwt-validation) | System.IdentityModel.Tokens.Jwt | A .NET 4.5 WPF application that authenticates a user and calls web API using Azure AD and OAuth 2.0 access tokens. The Web API manually processes the JWT access token using the JSON Web Token Handler. ![](https://github.com/Azure-Samples/active-directory-dotnet-webapi-manual-jwt-validation/blob/master/ReadmeFiles/Topology.png)

### [FAQ](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/wiki/FAQ)