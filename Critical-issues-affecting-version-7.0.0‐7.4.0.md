A bug involving JSON serialization was detect in [Microsoft.IdentityModel.JsonWebTokens](https://www.nuget.org/packages/Microsoft.IdentityModel.JsonWebTokens) version 7.0.0 and was fixed in version 7.4.0

Packages on nuget.org were updated to note they contain a critical bug. 

The issue is not related to security, but to availability. When the STS adds more fields to the OIDC document, the SDK hits the serialization bug. This causes the SDK to stop validating tokens.

Important: combining Microsoft.IdentityModel.Protocols.OpenIdConnect with Microsoft.IdentityModel.Tokens version 7.4.0 will also be affected.

