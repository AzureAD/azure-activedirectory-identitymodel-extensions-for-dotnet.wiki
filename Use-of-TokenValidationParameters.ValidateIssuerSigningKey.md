**TokenValidationParameters.ValidateIssuerSigningKey** 

**Purpose:**  to provide additional checks on the security key that signed a token. 

**Default:** **false**

[TokenValidationParameters.ValidateIssuerSigningKey](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/main/src/Microsoft.IdentityModel.Tokens/TokenValidationParameters.cs#L626) is used when you need to perform additional validation of the security key that was used to validate the signature of the token that was validated.

Normally this is not required because the user / runtime must set [IssuerSigningKey](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/b5b7ed8fb8ce513469b51b87c5f76314783b74e3/src/Microsoft.IdentityModel.Tokens/TokenValidationParameters.cs#L386) or [IssuerSigningKeys](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/b5b7ed8fb8ce513469b51b87c5f76314783b74e3/src/Microsoft.IdentityModel.Tokens/TokenValidationParameters.cs#L405) or in the case of custom security key retrieval the delegate [IssuerSigningKeyResolver](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/b5b7ed8fb8ce513469b51b87c5f76314783b74e3/src/Microsoft.IdentityModel.Tokens/TokenValidationParameters.cs#L398) ( [Definition](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/b5b7ed8fb8ce513469b51b87c5f76314783b74e3/src/Microsoft.IdentityModel.Tokens/TokenValidationParameters.cs#L53) ) for keys to be available for validating the signature on the token. By default, all tokens are required to be signed [RequireSignedTokens](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/b5b7ed8fb8ce513469b51b87c5f76314783b74e3/src/Microsoft.IdentityModel.Tokens/TokenValidationParameters.cs#L522). It is assumed that only keys from trusted sources are set.

If you need custom validation of the security key that signed the token you can:
* set [TokenValidationParameters.ValidateIssuerSigningKey](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/main/src/Microsoft.IdentityModel.Tokens/TokenValidationParameters.cs#L626) to **true**.
    * The default behavior is applicable to X509SecurityKey and checks that the certificate is not expired. No CRL or other checks are made.

*  set the delegate [IssuerSigningKeyValidator](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/b5b7ed8fb8ce513469b51b87c5f76314783b74e3/src/Microsoft.IdentityModel.Tokens/TokenValidationParameters.cs#L377) ( [Definition](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/b5b7ed8fb8ce513469b51b87c5f76314783b74e3/src/Microsoft.IdentityModel.Tokens/TokenValidationParameters.cs#L61) ) which will be called as part of validation.
