### RSA

| IdentityModel Target /<br>Algorithm name  | .NET 4.5 | .NET 4.5.1 | .NET 4.6.1 | .NET Standard 1.4 | .NET Standard 2.0 |
-------------- | ----- |------- | ------ | --------------- | ---------------
| **RsaSha256** <br>(`RS256`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| **RsaSha384** <br>(`RS384`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| **RsaSha512** <br>(`RS512`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| **RsaSha256Signature**<br> (`http://www.w3.org/2001/04/xmldsig-more#rsa-sha256`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| **RsaSha384Signature**<br> (`http://www.w3.org/2001/04/xmldsig-more#rsa-sha384`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| **RsaSha512Signature**<br> (`http://www.w3.org/2001/04/xmldsig-more#rsa-sha512`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| **RsaOAEP** <br>(`RS-OAEP`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| **RsaPKCS1** <br>(`RSA1_5`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| **RsaOaepKeyWrap** <br>(`http://www.w3.org/2001/04/xmlenc#rsa-oaep`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| **RsaSsaPssSha256** <br>(`PS256`) | :x: | :x: | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) |
| **RsaSsaPssSha384** <br>(`PS384`) | :x: | :x: | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) |
| **RsaSsaPssSha512** <br>(`PS512`) | :x: | :x: | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) |
| **RsaSsaPssSha256Signature**<br> (`http://www.w3.org/2007/05/xmldsig-more#sha256-rsa-MGF1`) | :x: | :x: | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) |
| **RsaSsaPssSha384Signature**<br> (`http://www.w3.org/2007/05/xmldsig-more#sha384rsa-MGF1`) | :x: | :x: | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) |
| **RsaSsaPssSha512Signature**<br> (`http://www.w3.org/2007/05/xmldsig-more#sha512-rsa-MGF1`) | :x: | :x: | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) | :white_check_mark: [(supported only by Windows CNG)](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/cross-platform-cryptography.md#rsa) |

***

### ECDsa
IdentityModel Target /<br>Algorithm name  | .NET 4.5 | .NET 4.5.1 | .NET 4.6.1 | .NET Standard 1.4 | .NET Standard 2.0
-------------- | ----- |------- | ------ | --------------- | ---------------
**EcdsaSha256** <br>(`ES256`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :white_check_mark: [(not supported on non-Windows systems)](https://aka.ms/IdentityModel/create-ecdsa) | :heavy_check_mark:
**EcdsaSha384** <br>(`ES384`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :white_check_mark: [(not supported on non-Windows systems)](https://aka.ms/IdentityModel/create-ecdsa) | :heavy_check_mark:
**EcdsaSha512** <br>(`ES512`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| :white_check_mark: [(not supported on non-Windows systems)](https://aka.ms/IdentityModel/create-ecdsa) | :heavy_check_mark:
**EcdsaSha256Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#ecdsa-sha256`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :white_check_mark: [(not supported on non-Windows systems)](https://aka.ms/IdentityModel/create-ecdsa) | :heavy_check_mark:
**EcdsaSha384Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#ecdsa-sha384`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :white_check_mark: [(not supported on non-Windows systems)](https://aka.ms/IdentityModel/create-ecdsa) | :heavy_check_mark:
**EcdsaSha512Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#ecdsa-sha512`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| :white_check_mark: [(not supported on non-Windows systems)](https://aka.ms/IdentityModel/create-ecdsa) | :heavy_check_mark:

***

### Hash
IdentityModel Target /<br>Algorithm name  | .NET 4.5 | .NET 4.5.1 | .NET 4.6.1 | .NET Standard 1.4 | .NET Standard 2.0
-------------- | ----- |------- | ------ | --------------- | ---------------
**Sha256** <br>(`SHA256`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| :heavy_check_mark:
**Sha384** <br>(`SHA384`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
**Sha512** <br>(`SHA512`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| :heavy_check_mark: | :heavy_check_mark:
**Sha256Digest** <br>(`http://www.w3.org/2001/04/xmlenc#sha256`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
**Sha384Digest** <br>(`http://www.w3.org/2001/04/xmldsig-more#sha384`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
**Sha512Digest** <br>(`http://www.w3.org/2001/04/xmlenc#sha512`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| :heavy_check_mark: | :heavy_check_mark:

***

### Symmetric
IdentityModel Target /<br>Algorithm name  | .NET 4.5 | .NET 4.5.1 | .NET 4.6.1 | .NET Standard 1.4 | .NET Standard 2.0
-------------- | ----- |------- | ------ | --------------- | ---------------
**Aes128CbcHmacSha256** <br>(`A128CBC-HS256`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| :heavy_check_mark:
**Aes192CbcHmacSha384** <br>(`A192CBC-HS384`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
**Aes256CbcHmacSha512** <br>(`A256CBC-HS512`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| :heavy_check_mark: | :heavy_check_mark:
**Aes128KW** <br>(`A128KW`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| :heavy_check_mark:
**Aes256KW** <br>(`A256KW`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| :heavy_check_mark: | :heavy_check_mark:
**HmacSha256** <br>(`HS256`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| :heavy_check_mark:
**HmacSha384** <br>(`HS384`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
**HmacSha512** <br>(`HS512`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
**HmacSha256Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#hmac-sha256`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| :heavy_check_mark:
**HmacSha384Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#hmac-sha384`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
**HmacSha512Signature** <br>(`http://www.w3.org/2001/04/xmldsig-more#hmac-sha512`) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:


