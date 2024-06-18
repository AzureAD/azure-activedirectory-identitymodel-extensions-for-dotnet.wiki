## Reminder
All the IdentityModel libraries must have the same version 8.0.0 in your project and including the recursive dependencies.

```shell
dotnet restore yourProject.csproj
dotnet list yourProject.csproj package  --include-transitive
```

to see the list of all packages dependencies.

## Introducing IdentityModel 8.x
We are excited to announce the release of IdentityModel 8.0.0, a major update to our popular .NET auth validation library.

## Migrating to IdentityModel 8.x (work in progress)

### Breaking changes

#### Dropping of NET 4.6.1 support
IdentityModel 8x no longer supports .net461, which has reached end of life and is no longer supported. See issue https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/issues/2544 for details.

#### No longer supporting two Identity Model .dlls
wo IdentityModel extension dlls Microsoft.IdentityModel.KeyVaultExtensions and Microsoft.IdentityModel.ManagedKeyVaultSecurityKey were using ADAL, which is no longer supported . The affected packages have been removed, as the replacement is to use [Microsoft.Identity.Web](https://github.com/AzureAD/microsoft-identity-web/wiki/Certificates). See issue https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/issues/2454 for details.

#### Removed Identity Model 7.x App Context Switches
AppContext.SetSwitch which were included in IdentityModel 7.x, have been removed and are the default in IdentityModel 8x. The result is a more performant IdentityModel by default. See [App Context Switches in Identity Model](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/wiki/App-Context-Switches-in-IdentityModel) and [PR #2644](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/pull/2644/files).

## Thank you to the community and our partners