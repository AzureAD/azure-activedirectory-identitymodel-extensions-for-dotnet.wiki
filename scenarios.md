### Introduction

The Microsoft .NET authentication libraries support scenarios involving **Protecting a Web App or API** ![image](https://user-images.githubusercontent.com/13203188/44856754-0c993480-ac23-11e8-82ef-e0eaa586b9c8.png) and **Acquiring security tokens** for a protected Web API ![image](https://user-images.githubusercontent.com/13203188/44856748-060abd00-ac23-11e8-8b69-cbe928bec23c.png). `Microsoft.IdentityModel.x` extensions is only about the former. 

For the later see [MSAL.NET scenarios](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/scenarios) 

#### Web Application signing in a user (and possibly calling a Web API in the name of the user)

To protected a Web App (signing in the user) you'll use ASP.NET or ASP.NET Core with the **ASP.NET Open ID Connect middleware**. Under the hood. This involves validating the token which is done by the [IdentityModel extensions for .NET](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/wiki) library

If you are interested in then calling an API in the name of the signed-in user see MSAL.NET's scenario [Web Application signing in a user and calling a Web API in the name of the user](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/scenarios#web-application-signing-in-a-user-and-calling-a-web-api-in-the-name-of-the-user)

![image](https://user-images.githubusercontent.com/13203188/44857464-b6c58c00-ac24-11e8-9509-103ada932b09.png)


#### Web API calling another downstream Web API in the name of the user for whom it was called

If you want your ASP.NET or ASP.NET Core protected Web API to call another Web API on behalf of the user represented by the access token was used to call you API, you will need to:
- validate the token. For this you'll use the **ASP.NET JWT middleware**. Under the hood. This also involves validating the token which is done by the [IdentityModel extensions for .NET](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/wiki) library, not MSAL.NET
- then you will need to acquire a token for the downstream Web API by using the MSAL.NET's ConfidentialClientApplication's. For more detail see MSAL.NET scenario: [Web API calling another downstream Web API in the name of the user for whom it was called](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/wiki/scenarios#web-api-calling-another-downstream-web-api-in-the-name-of-the-user-for-whom-it-was-called)

![image](https://user-images.githubusercontent.com/13203188/44927180-d7403400-ad53-11e8-95e6-37e32d476c8d.png)

#### Signing a client assertion

The two previous scenarios are about [validating a security token](ValidatingTokens). In some cases, you will also want to create yourself a security token. That will for example be the case if you want to create a signed client assertion. For more details about client assertions see [Client assertion in ADAL.NET](https://github.com/AzureAD/azure-activedirectory-library-for-dotnet/wiki/Client-credential-flows#clientassertion-in-adalnet)
 