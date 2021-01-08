### RSA

| IdentityModel Target /<br>Algorithm name  | .NET 4.5 | .NET 4.6.1 | .NET 4.7.2 | .NET Standard 2.0 |
| -------------- | :-----: | :------: | :------: | :---------------: |
| **RsaSha256** <br>(`RS256`) | ✅ | ✅ | ✅ | ✅ |
| **RsaSha384** <br>(`RS384`) | ✅ | ✅ | ✅ | ✅ |
| **RsaSha512** <br>(`RS512`) | ✅ | ✅ | ✅ | ✅ |
| **RsaSha256Signature**<br> (`http://www.w3.org/2001/04/xmldsig-more#rsa-sha256`) | ✅ | ✅ | ✅ | ✅ |
| **RsaSha384Signature**<br> (`http://www.w3.org/2001/04/xmldsig-more#rsa-sha384`) | ✅ | ✅ | ✅ | ✅ |
| **RsaSha512Signature**<br> (`http://www.w3.org/2001/04/xmldsig-more#rsa-sha512`) | ✅ | ✅ | ✅ | ✅ |
| **RsaOAEP** <br>(`RS-OAEP`) | ✅ | ✅ | ✅ | ✅ |
| **RsaPKCS1** <br>(`RSA1_5`) | ✅ | ✅ | ✅ | ✅ |
| **RsaOaepKeyWrap** <br>(`http://www.w3.org/2001/04/xmlenc#rsa-oaep`) | ✅ | ✅ | ✅ | ✅ |
| **RsaSsaPssSha256** <br>(`PS256`) | ❌ | [❓](#---supported-only-by-windows-cng-rsacryptoserviceprovider-doesnt-support-pss) | [❓](#---supported-only-by-windows-cng-rsacryptoserviceprovider-doesnt-support-pss) | [❔](#---not-available-on-unix-systems-running-net-core--21) |
| **RsaSsaPssSha384** <br>(`PS384`) | ❌ | [❓](#---supported-only-by-windows-cng-rsacryptoserviceprovider-doesnt-support-pss) | [❓](#---supported-only-by-windows-cng-rsacryptoserviceprovider-doesnt-support-pss) | [❔](#---not-available-on-unix-systems-running-net-core--21) |
| **RsaSsaPssSha512** <br>(`PS512`) | ❌ | [❓](#---supported-only-by-windows-cng-rsacryptoserviceprovider-doesnt-support-pss) | [❓](#---supported-only-by-windows-cng-rsacryptoserviceprovider-doesnt-support-pss) | [❔](#---not-available-on-unix-systems-running-net-core--21) |
| **RsaSsaPssSha256Signature**<br> (`http://www.w3.org/2007/05/xmldsig-more#sha256rsa-MGF1`) | ❌ | [❓](#---supported-only-by-windows-cng-rsacryptoserviceprovider-doesnt-support-pss) | [❓](#---supported-only-by-windows-cng-rsacryptoserviceprovider-doesnt-support-pss) | [❔](#---not-available-on-unix-systems-running-net-core--21) 
| **RsaSsaPssSha384Signature**<br> (`http://www.w3.org/2007/05/xmldsig-more#sha384rsa-MGF1`) | ❌ | [❓](#---supported-only-by-windows-cng-rsacryptoserviceprovider-doesnt-support-pss) | [❓](#---supported-only-by-windows-cng-rsacryptoserviceprovider-doesnt-support-pss) | [❔](#---not-available-on-unix-systems-running-net-core--21) 
| **RsaSsaPssSha512Signature**<br> (`http://www.w3.org/2007/05/xmldsig-more#sha512-rsa-MGF1`) | ❌ | [❓](#---supported-only-by-windows-cng-rsacryptoserviceprovider-doesnt-support-pss) | [❓](#---supported-only-by-windows-cng-rsacryptoserviceprovider-doesnt-support-pss) | [❔](#---not-available-on-unix-systems-running-net-core--21) |

#### ❓ - [Supported only by Windows CNG. RSACryptoServiceProvider doesn't support PSS.](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa)
#### ❔ - [Not available on Unix systems running .NET Core < 2.1.](https://github.com/dotnet/core/blob/master/release-notes/2.1/2.1.0-commit.md)

***

### ECDsa
IdentityModel Target /<br>Algorithm name  | .NET 4.5 | .NET 4.6.1 | .NET 4.7.2 | .NET Standard 2.0
| -------------- | :-----: | :------: | :------: | :---------------: |
**EcdsaSha256** <br>(`ES256`) | ✅ | ✅ | ✅ | ✅ 
**EcdsaSha384** <br>(`ES384`) | ✅ | ✅ | ✅ | ✅ 
**EcdsaSha512** <br>(`ES512`) | ✅ | ✅ | ✅ | ✅
**EcdsaSha256Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#ecdsa-sha256`) | ✅ | ✅ | ✅ | ✅ 
**EcdsaSha384Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#ecdsa-sha384`) | ✅ | ✅ | ✅ | ✅ 
**EcdsaSha512Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#ecdsa-sha512`) | ✅ | ✅ | ✅ | ✅

#### ❔ - [Not supported on non-Windows systems.](https://aka.ms/IdentityModel/create-ecdsa)

***

### Hash
IdentityModel Target /<br>Algorithm name  | .NET 4.5 | .NET 4.6.1 | .NET 4.7.2 | .NET Standard 2.0
| -------------- | :-----: | :------: | :------: | :---------------: |
**Sha256** <br>(`SHA256`) | ✅ | ✅ | ✅ | ✅
**Sha384** <br>(`SHA384`) | ✅ | ✅ | ✅ | ✅
**Sha512** <br>(`SHA512`) | ✅ | ✅ | ✅ | ✅
**Sha256Digest** <br>(`http://www.w3.org/2001/04/xmlenc#sha256`) | ✅ | ✅ | ✅ | ✅ 
**Sha384Digest** <br>(`http://www.w3.org/2001/04/xmldsig-more#sha384`) | ✅ | ✅ | ✅ | ✅ 
**Sha512Digest** <br>(`http://www.w3.org/2001/04/xmlenc#sha512`) | ✅ | ✅ | ✅ | ✅

***

### Symmetric
IdentityModel Target /<br>Algorithm name  | .NET 4.5 | .NET 4.6.1 | .NET 4.7.2 | .NET Standard 2.0
| -------------- | :-----: | :------: | :------: | :---------------: |
**Aes128CbcHmacSha256** <br>(`A128CBC-HS256`) | ✅ | ✅ | ✅ | ✅ 
**Aes192CbcHmacSha384** <br>(`A192CBC-HS384`) | ✅ | ✅ | ✅ | ✅ 
**Aes256CbcHmacSha512** <br>(`A256CBC-HS512`) | ✅ | ✅ | ✅ | ✅
**Aes128KW** <br>(`A128KW`) | ✅ | ✅ | ✅ | ✅ 
**Aes256KW** <br>(`A256KW`) | ✅ | ✅ | ✅ | ✅
**HmacSha256** <br>(`HS256`) | ✅ | ✅ | ✅ | ✅
**HmacSha384** <br>(`HS384`) | ✅ | ✅ | ✅ | ✅
**HmacSha512** <br>(`HS512`) | ✅ | ✅ | ✅ | ✅
**HmacSha256Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#hmac-sha256`) | ✅ | ✅ | ✅ | ✅
**HmacSha384Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#hmac-sha384`) | ✅ | ✅ | ✅ | ✅
**HmacSha512Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#hmac-sha512`) | ✅ | ✅ | ✅ | ✅