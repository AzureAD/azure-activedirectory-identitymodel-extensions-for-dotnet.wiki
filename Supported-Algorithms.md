### RSA

| IdentityModel Target /<br>Algorithm name  | .NET 4.5 | .NET 4.5.1 | .NET 4.6.1 | .NET Standard 1.4 | .NET Standard 2.0 |
| -------------- | :-----: | :-------: | :------: | :---------------: | :---------------: |
| **RsaSha256** <br>(`RS256`) | ✅ | ✅ | ✅  | ✅ | ✅ |
| **RsaSha384** <br>(`RS384`) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **RsaSha512** <br>(`RS512`) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **RsaSha256Signature**<br> (`http://www.w3.org/2001/04/xmldsig-more#rsa-sha256`) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **RsaSha384Signature**<br> (`http://www.w3.org/2001/04/xmldsig-more#rsa-sha384`) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **RsaSha512Signature**<br> (`http://www.w3.org/2001/04/xmldsig-more#rsa-sha512`) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **RsaOAEP** <br>(`RS-OAEP`) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **RsaPKCS1** <br>(`RSA1_5`) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **RsaOaepKeyWrap** <br>(`http://www.w3.org/2001/04/xmlenc#rsa-oaep`) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **RsaSsaPssSha256** <br>(`PS256`) | ❌ | ❌ | ❔ <br/>  [(supported only by Windows CNG / RSACryptoServiceProvider doesn't support PSS)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | ❔ <br/>  [(Not available on Unix systems running .NET Core < 2.1)](https://github.com/dotnet/core/blob/master/release-notes/2.1/2.1.0-commit.md) | ❔ <br/> [(Not available on Unix systems running .NET Core < 2.1)](https://github.com/dotnet/core/blob/master/release-notes/2.1/2.1.0-commit.md) |
| **RsaSsaPssSha384** <br>(`PS384`) | ❌ | ❌ | ❔ <br/>  [(supported only by Windows CNG / RSACryptoServiceProvider doesn't support PSS)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | ❔ <br/>  [(Not available on Unix systems running .NET Core < 2.1)](https://github.com/dotnet/core/blob/master/release-notes/2.1/2.1.0-commit.md) | ❔ <br/>  [(Not available on Unix systems running .NET Core < 2.1 )](https://github.com/dotnet/core/blob/master/release-notes/2.1/2.1.0-commit.md) |
| **RsaSsaPssSha512** <br>(`PS512`) | ❌ | ❌ | ❔ <br/>  [(supported only by Windows CNG / RSACryptoServiceProvider doesn't support PSS)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | ❔ <br/>  [(Not available on Unix systems running .NET Core < 2.1)](https://github.com/dotnet/core/blob/master/release-notes/2.1/2.1.0-commit.md) | ❔ <br/>  [(Not available on Unix systems running .NET Core < 2.1)](https://github.com/dotnet/core/blob/master/release-notes/2.1/2.1.0-commit.md) | ❌ | ❌ | ❔ <br/>  [(supported only by Windows CNG / RSACryptoServiceProvider doesn't support PSS)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | ❔ <br/>  [(Not available on Unix systems running .NET Core < 2.1)](https://github.com/dotnet/core/blob/master/release-notes/2.1/2.1.0-commit.md) | ❔ <br/>  [(Not available on Unix systems running .NET Core < 2.1)](https://github.com/dotnet/core/blob/master/release-notes/2.1/2.1.0-commit.md) |
| **RsaSsaPssSha384Signature**<br> (`http://www.w3.org/2007/05/xmldsig-more#sha384rsa-MGF1`) | ❌ | ❌ | ❔ <br/>  [(supported only by Windows CNG / RSACryptoServiceProvider doesn't support PSS)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | ❔ <br/>  [(Not available on Unix systems running .NET Core < 2.1)](https://github.com/dotnet/core/blob/master/release-notes/2.1/2.1.0-commit.md) | ❔ <br/>  [(Not available on Unix systems running .NET Core < 2.1)](https://github.com/dotnet/core/blob/master/release-notes/2.1/2.1.0-commit.md)|
| **RsaSsaPssSha512Signature**<br> (`http://www.w3.org/2007/05/xmldsig-more#sha512-rsa-MGF1`) | ❌ | ❌ | ❔ <br/>  [(supported only by Windows CNG / RSACryptoServiceProvider doesn't support PSS)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | ❔ <br/>  [(Not available on Unix systems running .NET Core < 2.1)](https://github.com/dotnet/core/blob/master/release-notes/2.1/2.1.0-commit.md)| ❔ <br/>  [(Not available on Unix systems running .NET Core < 2.1)](https://github.com/dotnet/core/blob/master/release-notes/2.1/2.1.0-commit.md) |

***

### ECDsa
IdentityModel Target /<br>Algorithm name  | .NET 4.5 | .NET 4.5.1 | .NET 4.6.1 | .NET Standard 1.4 | .NET Standard 2.0
| -------------- | :-----: | :-------: | :------: | :---------------: | :---------------: |
**EcdsaSha256** <br>(`ES256`) | ✅ | ✅ | ✅ | ❔ <br/>  [(not supported on non-Windows systems)](https://aka.ms/IdentityModel/create-ecdsa) | ✅
**EcdsaSha384** <br>(`ES384`) | ✅ | ✅ | ✅ | ❔ <br/>  [(not supported on non-Windows systems)](https://aka.ms/IdentityModel/create-ecdsa) | ✅
**EcdsaSha512** <br>(`ES512`) | ✅ | ✅ | ✅| ❔ <br/>  [(not supported on non-Windows systems)](https://aka.ms/IdentityModel/create-ecdsa) | ✅
**EcdsaSha256Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#ecdsa-sha256`) | ✅ | ✅ | ✅ | ❔ <br/>  [(not supported on non-Windows systems)](https://aka.ms/IdentityModel/create-ecdsa) | ✅
**EcdsaSha384Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#ecdsa-sha384`) | ✅ | ✅ | ✅ | ❔ <br/>  [(not supported on non-Windows systems)](https://aka.ms/IdentityModel/create-ecdsa) | ✅
**EcdsaSha512Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#ecdsa-sha512`) | ✅ | ✅ | ✅| ❔ <br/>  [(not supported on non-Windows systems)](https://aka.ms/IdentityModel/create-ecdsa) | ✅

***

### Hash
IdentityModel Target /<br>Algorithm name  | .NET 4.5 | .NET 4.5.1 | .NET 4.6.1 | .NET Standard 1.4 | .NET Standard 2.0
| -------------- | :-----: | :-------: | :------: | :---------------: | :---------------: |
**Sha256** <br>(`SHA256`) | ✅ | ✅ | ✅ | ✅| ✅
**Sha384** <br>(`SHA384`) | ✅ | ✅ | ✅ | ✅ | ✅
**Sha512** <br>(`SHA512`) | ✅ | ✅ | ✅| ✅ | ✅
**Sha256Digest** <br>(`http://www.w3.org/2001/04/xmlenc#sha256`) | ✅ | ✅ | ✅ | ✅ | ✅
**Sha384Digest** <br>(`http://www.w3.org/2001/04/xmldsig-more#sha384`) | ✅ | ✅ | ✅ | ✅ | ✅
**Sha512Digest** <br>(`http://www.w3.org/2001/04/xmlenc#sha512`) | ✅ | ✅ | ✅| ✅ | ✅

***

### Symmetric
IdentityModel Target /<br>Algorithm name  | .NET 4.5 | .NET 4.5.1 | .NET 4.6.1 | .NET Standard 1.4 | .NET Standard 2.0
| -------------- | :-----: | :-------: | :------: | :---------------: | :---------------: |
**Aes128CbcHmacSha256** <br>(`A128CBC-HS256`) | ✅ | ✅ | ✅ | ✅| ✅
**Aes192CbcHmacSha384** <br>(`A192CBC-HS384`) | ✅ | ✅ | ✅ | ✅ | ✅
**Aes256CbcHmacSha512** <br>(`A256CBC-HS512`) | ✅ | ✅ | ✅| ✅ | ✅
**Aes128KW** <br>(`A128KW`) | ✅ | ✅ | ✅ | ✅| ✅
**Aes256KW** <br>(`A256KW`) | ✅ | ✅ | ✅| ✅ | ✅
**HmacSha256** <br>(`HS256`) | ✅ | ✅ | ✅ | ✅| ✅
**HmacSha384** <br>(`HS384`) | ✅ | ✅ | ✅ | ✅ | ✅
**HmacSha512** <br>(`HS512`) | ✅ | ✅ | ✅ | ✅ | ✅
**HmacSha256Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#hmac-sha256`) | ✅ | ✅ | ✅ | ✅| ✅
**HmacSha384Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#hmac-sha384`) | ✅ | ✅ | ✅ | ✅ | ✅
**HmacSha512Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#hmac-sha512`) | ✅ | ✅ | ✅ | ✅ | ✅


