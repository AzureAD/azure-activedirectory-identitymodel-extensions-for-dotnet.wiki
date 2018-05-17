### Reason for change
Asp.Net Core uses IdentityModel 5.x for runtime support. IdentityModel 4.x uses System.IdentityModel.dll for Crypto, Token and Key support. It was not possible or desirable to port System.IdentityModel.dll to .Net Core, so IdentityModel 5.x was developed from the ground up to provide targets for .Net Core and .Net Desktop applications. 

This left developers in a bad spot. We updated Katana 4.x to take a dependency on IdentityModel 5.x and are committed to maintaining back-compat moving forward.

### Dependency details
#### Katana 3.x uses IdentityModel 4.x for runtime suppport (some open source, some not).
1. Microsoft.IdentityModel.Protocol.Extensions - open source
2. System.IdentityModel - .NetDesktop
3. System.IdentityModel.Tokens.Jwt - open source

#### Katana 4.x uses IdentityModel 5.x for runtime support (all open source)
1. Microsoft.IdentityModel.Logging
2. Microsoft.IdentityModel.Protocols
3. Microsoft.IdentityModel.Protocols.OpenIdConnect
4. Microsoft.IdentityModel.Protocols.WsFederation
5. Microsoft.IdentityModel.Tokens
6. Microsoft.IdentityModel.Tokens.Saml
7. Microsoft.IdentityModel.Xml
8. System.IdentityModel.Tokens.Jwt

### Users coding to Katana API's should see no changes, _however ..._
#### It is important when upgrading to Katana 4.0, to remove all references to IdentityModel 4.x above in your project file.
1. System.IdentityModel.Tokens.Jwt
2. Microsoft.IdentityModel.Protocol.Extensions

#### Katana 4.x doesn't support .Net 45 target. 
1. You must upgrade your project to a minimum .Net 4.5.1

#### Adding a dependency on any IdentityModel 5.x assembly in a Katana 3.x project
1. Users have had breaking experiences when simply upgrading System.IdentityModel.Tokens.Jwt from 4.x to 5.x.

#### If you are coding to IdentityModel or derived classes
1. Conceptually we now use _SecurityKey_ instead of _SecurityToken_ for crypto operations. This will break users that are adding _keys_ for validation. Just return _SecurityKey_.
2. Types have moved into different namespaces. For example TokenValidationParameters is now in Microsoft.IdentityModel.Tokens rather than System.IdentityModel.Tokens.Jwt. There are several such changes.
3. Exceptions _id's_ those (IDxxxx numbers) have changed. Each Assembly has had a numerical space set aside for it's _id's_. So some may have changed. This allows us to return unique _id's_ for all errors.
4. Microsoft.IdentityModel.Tokens types are used for _SecurityToken_ , _SecurityKey_ and _CryptoOperations_. There is quite a bit of conceptional difference between the old and new. Previous versions of IdentityModel viewed a _SecurityKey_ as having intelligence and could return an algorithm. We now think of _SecurityKey_ as just data that is used by a CryptoOperator (such as _SignatureProvider_) to perform operations. 

