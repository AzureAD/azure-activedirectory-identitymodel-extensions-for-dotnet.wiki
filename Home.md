Welcome to the azure-activedirectory-identitymodel-extensions-for-dotnet wiki!

### Getting started

This repository, Identity Model Extensions contains the source code for 6 NuGet packages:

NuGet package | Description
------------- | -----------
[Microsoft.IdentityModel.Logging](https://www.nuget.org/packages/Microsoft.IdentityModel.Logging) | Includes Event Source based logging support.
[Microsoft.IdentityModel.Protocol.Extensions](https://www.nuget.org/packages/Microsoft.IdentityModel.Protocol.Extensions) | Provides an assembly containing classes which extend the .NET Framework 4.5 with base constructs from the OpenId Connect and WS-Federation protocols
[Microsoft.IdentityModel.Protocols](https://www.nuget.org/packages/Microsoft.IdentityModel.Protocols) | Provides base protocol support for OpenIdConnect and WsFederation.
[Microsoft.IdentityModel.Protocols.OpenIdConnect](https://www.nuget.org/packages/Microsoft.IdentityModel.Protocols.OpenIdConnect) | Includes types that provide support for OpenIdConnect protocol.
[Microsoft.IdentityModel.Protocols.WsFederation](https://www.nuget.org/packages/Microsoft.IdentityModel.Protocols.WsFederation) | Includes types that provide support for WsFederation protocol.
[Microsoft.IdentityModel.Tokens](https://www.nuget.org/packages/Microsoft.IdentityModel.Tokens) |Includes types that provide support for SecurityTokens, Cryptographic operations: Signing, Verifying Signatures, Encryption.
[Microsoft.IdentityModel.Tokens.Saml](https://www.nuget.org/packages/Microsoft.IdentityModel.Tokens.Saml) | Includes types that provide support for SamlTokens version 1 and 2.
[Microsoft.IdentityModel.Xml](https://www.nuget.org/packages/Microsoft.IdentityModel.Xml) | Includes types that provide support for Reading / Writing XML with Enveloped Signatures.
[System.IdentityModel.Tokens.Jwt](https://www.nuget.org/packages/System.IdentityModel.Tokens.Jwt) | Includes types that provide support for creating, serializing and validating JSON Web Tokens.

### Samples

Sample | Illustrates | Description 
------ | -------- | -----------
[active-directory-dotnet-webapi-manual-jwt-validation](http://github.com/azure-samples/https://GitHub/azure-samples/active-directory-dotnet-native-desktop) | System.IdentityModel.Tokens.Jwt | A .NET 4.5 WPF application that authenticates a user and calls web API using Azure AD and OAuth 2.0 access tokens. The Web API manually processes the JWT access token using the JSON Web Token Handler. ![](https://github.com/Azure-Samples/active-directory-dotnet-webapi-manual-jwt-validation/blob/master/ReadmeFiles/Topology.png)

### FAQ