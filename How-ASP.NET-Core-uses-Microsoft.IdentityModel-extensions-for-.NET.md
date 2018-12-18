This article discusses the interactions between ASP.NET Core and  Microsoft.IdentityModel extensions for .NET

ASP.NET Core enables you to create:
- Web applications, signing-in users (and possibly calling Web APIs)
- Protected Web APIs (possibly calling Web APIs)

ASP.NET Core (like ASP.NET) leverages the notion of Middleware. Depending on the type of app above, the middleware you'll use will be different:
- OpenIdConnect middleware for Web Apps sign-ing in users
- JwtBearer for protected Web APIs

In any case, ASP.NET Core will validate token using Microsoft.IdentityModel extensions for .NET, and you can control what you want to validate using the TokenValidationParameters class.

In the cases where ASP.NET Core needs to sign-in users, it will call Azure AD (or another Security Token Service), and for this it will leverage the OpenIdConnect message.

## Web Apps signing-in users with Azure AD

