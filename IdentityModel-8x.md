## Reminder
All the IdentityModel libraries must have the same version 8.0.0 in your project and including the recursive dependencies.

```shell
dotnet restore yourProject.csproj
dotnet list yourProject.csproj package  --include-transitive
```

to see the list of all packages dependencies.

## Introducing IdentityModel 8.x
We are excited to announce the release of IdentityModel 7.0.0, a major update to our popular .NET auth validation library.

# Migrating to IdentityModel 8.x (work in progress)

### Breaking changes

#### Removed Identity Model 7.x App Context Switches
AppContext.SetSwitch which were included in IdentityModel 7.x, have been removed and are the default in IdentityModel 8x. The result is a more performant IdentityModel by default. See [App Context Switches in Identity Model](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/wiki/App-Context-Switches-in-IdentityModel) and [PR #2644](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/pull/2644/files).