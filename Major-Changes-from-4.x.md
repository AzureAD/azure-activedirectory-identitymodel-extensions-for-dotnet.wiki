* Dropped support for WsFederation and Saml.
* SecurityKey is used for token validation instead of SecurityToken.
* CryptoProviderFactory provides all the extensibility to control and customize crypto support.
* Dropped support for reading and writing JWT tokens embedded in XML.
* Removed dependency on System.IdentityModel.dll.
* Replaced JavaScriptSerializer with Json.Net serializer. Deserializing int results in an Int64 object by default instead of Int32.
* Replaced the static ClaimType maps on JwtSecurityTokenHandler with instances.
* Refactoring
* Microsoft.IdentityModel.Protocol.Extensions is refactored into:
* Microsoft.IdentityModel.Protocols: Includes protocol agnostic classes, e.g. ConfigurationManager.
* Microsoft.IdentityModel.Protocols.OpenIdConnect: Includes OpenIdConnect specific support e.g. OpenIdConnectMessage, OpenIdConnectConfiguration, OpenIdConnectProtocolValidator etc.
* System.IdentityModel.Tokens is refactored into:
* Microsoft.IdentityModel.Tokens: Includes support for crypto operations and other classes that are not token format specific e.g. CryptoProviderFactory, TokenValidationParameters etc.
* System.IdentityModel.Tokens.Jwt: Includes classes for handling jwt tokens e.g. JwtSecurityTokenHandler.
* [Click here for a full list of bug fixes in 5.x.](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aclosed%20label%3A%22Fix%205.x%22%20).