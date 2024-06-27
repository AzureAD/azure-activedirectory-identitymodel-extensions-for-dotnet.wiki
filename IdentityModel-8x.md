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
IdentityModel 8x no longer supports .net461, which has reached end of life and is no longer supported. See issue [#2544](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/issues/2544) for details. The table below contains changes encountered when upgrading to newer .NET versions from 4.6.1.

File | What Changes | Versions change occurs in
-- | -- | --
src/Microsoft.IdentityModel.Tokens/ECDsaAdapter.cs | Using ECParams vs CNGKey to generate ECDsaFunction… This happens as an internal abstraction when creating an ECDsaSecurityKey | <ul><li>NET 4.7.2</li><li>NET 6.0+</li></ul>
src/Microsoft.IdentityModel.Tokens/Utility.cs | When evaluating IsHttps(Uri uri) uses Uri.UriSchemeHttps to compare for equality rather than just the string “https” | <ul><li>NET 4.7.2</li><li>NET Standard 2.0</li><li>NET 6.0+</li></ul>


#### No longer supporting two Identity Model .dlls
wo IdentityModel extension dlls Microsoft.IdentityModel.KeyVaultExtensions and Microsoft.IdentityModel.ManagedKeyVaultSecurityKey were using ADAL, which is no longer supported . The affected packages have been removed, as the replacement is to use [Microsoft.Identity.Web](https://github.com/AzureAD/microsoft-identity-web/wiki/Certificates). See issue https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/issues/2454 for details.

#### Removed Identity Model 7.x App Context Switches
AppContext.SetSwitch which were included in IdentityModel 7.x, have been removed and are the default in IdentityModel 8x. The result is a more performant IdentityModel by default. See [App Context Switches in Identity Model](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/wiki/App-Context-Switches-in-IdentityModel) and [PR #2644](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/pull/2644/files).

## Thank you to the community and our partnersFile
	
What Changes
	
Versions change occurs in


[src/Microsoft.IdentityModel.Tokens/ECDsaAdapter.cs](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/pull/2642/files#diff-0666ee33da6073b95b37d96b73f3337b67a08c4d92ec7c45bdd4408f3ffb6e6a)
	
Using ECParams vs CNGKey to generate ECDsaFunction… This happens as an internal abstraction for the
	
- NET 4.7.2 
- NET 6.0+


[src/Microsoft.IdentityModel.Tokens/Utility.cs](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/pull/2642/files#diff-f0a8b3d6a2cc314ec67ca698264f2fbac6e14021e4ab4640e8dc091055374a1a)
	
When evaluating IsHttps(Uri uri) uses Uri.UriSchemeHttps to compare for equality rather than just the string “https”
	
- NET 4.7.2
- NET Standard 2.0
- NET 6.0+