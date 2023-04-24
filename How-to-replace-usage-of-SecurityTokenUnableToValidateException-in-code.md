Beginning with [6.28.0](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/releases/tag/6.28.0),  `SecurityTokenUnableToValidateException` is no longer getting thrown by `Microsoft.IdentityModel`/Wilson. In the 7.* major release of Wilson this exception type will be removed completely.

Callers of Wilson should be sure to handle `SecurityTokenValidationException`s individually, or at the very least, handle all exception types of `SecurityTokenValidationException`.

If you were previously ONLY handling `SecurityTokenUnableToValidateException`, you should replace that with `SecurityTokenValidationException` and ideally have exception handling for derrived types (e.g. `SecurityTokenExpiredException`,  `SecurityTokenInvalidIssuerException`, `SecurityTokenNotYetValidException`, etc.)

More detailed exception handling guidance can be found: [TODO, Brent to share exception handling guidance for Wilson]().