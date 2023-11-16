# IdentityModel 7x

## Reminder
All the IdentityModel libraries must have the same version 7.0.0 in your project and including the recursive dependencies.

```shell
dotnet restore yourProject.csproj
dotnet list yourProject.csproj package  --include-transitive
```

to see the list of all packages dependencies.

## Introducing IdentityModel 7.x: A more performant & AOT compatible auth library

We are excited to announce the release of IdentityModel 7.0.0, a major update to our popular .NET auth validation library. This new version introduces several improvements related to serialization and consistency in the API, which will provide a better user experience for developers, as well as full AOT compatibility on .NET, and huge perf improvements compared to 6x.

## Performance improvements

Working closely with Stephen Toub and the .NET perf army, we were able to make considerable perf improvements for IdentityModel 7, building on RSA crypto improvements already in .NET8.

### Comparison between JsonWebToken (new) on .NET 8 and JwtSecurityToken (legacy) on .NET 472
<img src="https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/assets/19942418/42e6b956-bf8b-4397-826c-6941dd8b310c" width="900"/>


#### Initial perf assessments with .NET7 _and_ System.IdentityModel.Tokens.JWT 6.31.0 compared to .NET8 _and_ IdentityModel 7.0.0 using `JsonWebTokenHandler`

CPU|1 token|10 tokens|100 tokens|1000 tokens|10000 tokens
--|--|--|--|--|--|
.NET7|51|91|100|100|100
.NET8|42|70|100|100|100

RPS|1 token|10 tokens|100 tokens|1000 tokens|10000 tokens
--|--|--|--|--|--|
.NET7|565.54|554.54|131|15.01|1.9
.NET8|569.34|562.94|193.52|22.32|2.38

_Efficiency = RPS / CPU_
Efficiency|1 token|10 tokens|100 tokens|1000 tokens|10000 tokens
--|--|--|--|--|--|
.NET7|11.089|6.094|1.310|0.150|0.019
.NET8|13.556|8.042|1.935|0.223|0.024

_Throughput = Processed MBytes / 60_

The throughput measures how many bytes are received in the client per second
Throughput MB/sec|1 token|10 tokens|100 tokens|1000 tokens|10000 tokens
--|--|--|--|--|--|
.NET7|107.31|102.86|22.77|2.63|0.287
.NET8|106.72|105.1|34.28|4.08|0.429

We are excited to deliver these perf improvements, as well as full AOT compatibility. Updating your service to .NET8 and IdentityModel 7x means your service benefits from meaningful improvements reflected in COGs, throughput, and latency.

## Migrating to IdentityModel 7.x (work in progress)
### Serialization Issues

One of the main improvements in IdentityModel 7.x is related to serialization issues. Previously, IdentityModel used Newtonsoft for JSON serialization, but now it uses `System.Text.Json`. While this change provides better performance and AOT compatibility with .NET, it also means that there may be some subtle differences in serialization that users need to be aware of.

For example, some of our types that are based on JSON specs have settable collections. However, .NET best practices recommend not having setters on properties with collections. Therefore, we have removed the setters on these collections, which may result in some differences in behavior for users who use different serialization logic.

Additionally, when JSON is being deserialized into an object and the property name in the JSON does not match any property in the type, there is a model to place the deserialized JSON into the property `AdditionalData.Dictionary<string, object>`. We have made improvements to how unknown properties are handled during deserialization to provide a more consistent user experience.

### Consistency in the API

Another improvement in IdentityModel 7.x is related to consistency in the API. Specifically, we have made changes to how unknown properties are handled during deserialization to provide a more consistent user experience. Previously, when unknown properties were encountered during deserialization, they were stored in internal objects. However, in the new version, complex unknown types are exposed as `JsonElement` that you can examine for the underlying type.

We have also removed setters on properties with collections to follow best practices and present a consistent API. While this may result in some differences in behavior for users who use different serialization logic, we believe that it is an important step towards providing a more consistent user experience.

### Breaking changes

If you are currently using IdentityModel, you may need to make some changes to migrate to version 7.x. Specifically, you should be aware of the following breaking changes:

#### Dropping of NET 4.5.2 support
IdentityModel no longer supports [.NET framework 4.5.2](https://devblogs.microsoft.com/dotnet/net-framework-4-5-2-4-6-4-6-1-will-reach-end-of-support-on-april-26-2022/), which reached end of support on April 24, 2022. It's recommended to migrate to [.NET 8](https://learn.microsoft.com/en-us/dotnet/architecture/porting-existing-aspnet-apps/summary), which has considerable perf improvements compared to [.NET 7](https://devblogs.microsoft.com/dotnet/performance_improvements_in_net_7/), Stephen Toub's .NET 8 perf blog is coming soon. Dropping .NET 452 allowed IdentityModel to be fully Ahead of Time (AOT) compatible.

#### Sync over Async

- `ValidateToken` was a sync method calling an async method, which can lead to [threadpool starvation when on the hot path](https://devblogs.microsoft.com/pfxteam/should-i-expose-synchronous-wrappers-for-asynchronous-methods/), this method has been deprecated, please use `ValidateTokenAsync` instead. See issue [#2253](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/issues/2253) for details.

#### Fixed Year2038 Bug

- `JwtPayload.Exp`, `.Iat`, `.Nbf` was returning values as `int` which does not handle dates after Tue, 19 Jan 2038 03:14:07 GMT. These are marked as obsolete and new methods return a long instead, please use `public long? Expiration` and `public long? NotBefore` instead. See issue [#2266](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/issues/2266) for details.

#### Fixed Loose 'Sub' Claim Parsing

- `JwtPayload.Sub`, was strictly enforced as a `String` per [Jwt specifications](https://www.rfc-editor.org/rfc/rfc7519#section-4.1.2:~:text=4.1.2.%20%20%22sub%22%20(Subject)%20Claim%0A%0A%20%20%20The,of%20this%20claim%20is%20OPTIONAL.). However, in order to accommodate a subset of customer who are setting the `sub` claim as a `Number`, we've made changes to enable `sub` claim to be set as a `Number` or `String`. Lastly, it was also discovered that, we used to allow 'sub' claim to be an `Array` which, will no longer be allowed moving forward. See issue [#2398](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/pull/2398) for details.

## Thank you to the community and our partners

Bringing you a more performant IdentityModel with full AOT compatibility in .NET 8 has been a team effort on many fronts. 

Huge thank you to our colleagues in DevDiv, @stephentoub, @davidfowl, @eerhardt, @Tratcher, @halter73, @BrennanConroy, and @captainsafia. 

Huge thank you to our community members, @kevinchalet, @Cyberboss, @cakescience, @brockallen, @leastprivilege, and @josephdecock, who gave feedback early on with previews 1-5 which enabled us to catch regressions quickly and ensure the breaking changes were as minimal as possible. 

Finally, thanks to our dev team, @brentschmaltz, @keegan-caruso, @westin-m, our lead @jennyf19, and our PM, @jmprieur, for delivering on these improvements. We are looking forward to delivering more value across our suite of Microsoft auth SDKs.

### Questions, feedback, comments?

Please join the [discussion on IdentityModel 7](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/discussions/2092) or open an issue in the repo.