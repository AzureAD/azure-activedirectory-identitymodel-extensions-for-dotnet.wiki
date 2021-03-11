When signing and verifying tokens, we create `SignatureProviders` using the `CryptoProviderFactory`. By default, the value of `CryptoProviderFactory.CacheSignatureProviders` is set to true and `SignatureProviders` are cached. The cache key used is composed of security key type, security key internal ID, algorithm, and type of `SignatureProvider`. If a `SignatureProvider` with the same key already exists, it is NOT replaced and a new one is NOT added.

Before version 6.9.0, a simple `ConcurrentDictionary` was used for caching signature providers. This meant that the cache had no size limit or eviction policies, and had the potential of overflowing.

In version 6.9.0, the cache was modified to have a size limit and to automatically evict entries upon reaching 95% of max capacity. On the netstandard2.0 target, `Microsoft.Extensions.Caching.Memory.MemoryCache` is used to achieve this. On the net45, net461, and net 472 desktop targets, we are using our own implementation of a simple LRU cache. The size limit of this cache can be modified by changing the value of `SizeLimit` on the `CryptoProviderCacheOptions`.

_IMPORTANT NOTES:_ 
* When creating a signature provider with `CryptoProviderFactory.CacheSignatureProviders = true`, it is important not to dispose of the keying material associated with that `SignatureProvider` while it is still in the cache. 
* `SignatureProviders` that have key with an empty `InternalId` property will not be cached.