By default, we do not include any potential PII (personally identifiable information) in our exceptions in order to be in compliance with [GDPR](https://gdpr.eu/).

If you need to see the full information present in exceptions, please set [IdentityModelEventSource.ShowPII](https://docs.microsoft.com/en-us/dotnet/api/microsoft.identitymodel.logging.identitymodeleventsource.showpii?view=azure-dotnet) to true.

`IdentityModelEventSource.ShowPII = true;`

# Avoid logging the signatures from JWS and authentication tag from JWE when PII is on.

By default, the logger will not log the complete token for security purposes.

## How we log the disarmed token:

1. For SecurityToken: A new interface is introduced: [Microsoft.IdentityModel.Logging.ISafeLogSecurityArtifact](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/dev/src/Microsoft.IdentityModel.Logging/ISafeLogSecurityArtifact.cs) with a single method UnsafeToString(). SecurityToken will implementations (JsonWebToken, JwtSecurityToken,SAML, etc.) the interface and will provide an implementation of UnsafeToString() to return the complete encoded token. 
> NOTE: The ToString() method is used for return the encoded token without signature or authentication tag.

2. For type of object that is not able modified (such as ‘string’): Struct [SecurityArtifact](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/dev/src/Microsoft.IdentityModel.Logging/SecurityArtifact.cs) can be used to wrap the object and provide a callback to Log appropriately.
### How to use the wrapper:
` LogHelper.MarkAsSecurityArtifact(EncodedToken, ToString callback)`

If you need to log the complete token in logs when ShowPII is set to true, please set[IdentityModelEventSource.LogCompleteSecurityArtifact](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/eeaa61ba4887ded80875ed5659aa8a7c04b1da96/src/Microsoft.IdentityModel.Logging/IdentityModelEventSource.cs#L41) to true.

`IdentityModelEventSource.LogCompleteSecurityArtifact = true;`