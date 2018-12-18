This article discusses the interactions between ASP.NET Core and  Microsoft.IdentityModel extensions for .NET

ASP.NET Core enables you to create:
- Web applications, signing-in users (and possibly calling Web APIs)
- Protected Web APIs (possibly calling Web APIs)

ASP.NET Core (like ASP.NET) leverages the notion of Middleware. Depending on the type of app above, the middleware you'll use will be different:
- OpenIdConnect middleware for Web Apps sign-ing in users
- JwtBearer for protected Web APIs

In any case, ASP.NET Core will validate token using Microsoft.IdentityModel extensions for .NET, and you can control what aspects of the security tokens you want to [validate](ValidatingTokens) using the [TokenValidationParameters](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/dev/src/Microsoft.IdentityModel.Tokens/TokenValidationParameters.cs) class.

In the cases where ASP.NET Core needs to sign-in users, it will call Azure AD (or another Security Token Service), and for this it will leverage the [OpenIdConnectMessage](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/dev/src/Microsoft.IdentityModel.Protocols.OpenIdConnect/OpenIdConnectMessage.cs). It will send such a message to the STS, and will receive another message from the STS. Then from this message will progressively be transformed, extracting the identity of the user (into a ClaimsPrincipal object).

## Web Apps signing-in users with Azure AD

An example of ASP.NET Core app sing-in users with Azure AD is available from the following sample: [active-directory-aspnetcore-webapp-openidconnect-v2](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/blob/aspnetcore2-2). In particular, in the [Startup.cs](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/blob/aspnetcore2-2/Startup.cs) class, you'll notice the [ConfigureServices](https://github.com/Azure-Samples/active-directory-aspnetcore-webapp-openidconnect-v2/blob/aspnetcore2-2/Startup.cs#L27) method. This methods, between other things calls `services.Configure<OpenIdConnectOptions>()` and this method has an argument `options` (of type `OpenIdConnectOptions` which is an ASP.NET Core security concept). `options` has a property named `TokenValidationParameters`, of type [TokenValidationParameters](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/dev/src/Microsoft.IdentityModel.Tokens/TokenValidationParameters.cs), which is from this library.

```CSharp
 services.Configure<OpenIdConnectOptions>(AzureADDefaults.OpenIdScheme, options =>
 {
  . . . 

  // If you want to restrict the users that can sign-in to several organizations
  // Set the tenant value in the appsettings.json file to 'organizations', set
  // ValidateIssuer, above to 'true', and add the issuers you want to accept to the
  // options.TokenValidationParameters.ValidIssuers collection
   options.TokenValidationParameters.ValidateIssuer = false;
 });
```



