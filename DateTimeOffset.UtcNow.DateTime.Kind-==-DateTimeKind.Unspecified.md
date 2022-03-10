**When using DateTimeOffset.**

Consider the following code:
```cs
JwtSecurityToken jwtSecurityToken = new JwtSecurityToken(expires: DateTimeOffset.UtcNow.DateTime.AddMinutes(15));
```
The DateTime instance passed to the ctor, will have the UTC time, but the Kind property will be DateTimeKind.Unspecified.
Internally 
```cs
EpochTime.GetIntDate(DateTime);
```
will get called where DateTime.ToUniversalTime() will be called and the UTC time will be changed.

Most likely this is not what the use wants.

The following will work as expected.
```cs
JwtSecurityToken jwtSecurityToken = new JwtSecurityToken(expires: DateTimeOffset.DateTime.AddMinutes(15));
JwtSecurityToken jwtSecurityToken = new JwtSecurityToken(expires: DateTime.UtcNow.AddMinutes(15));
JwtSecurityToken jwtSecurityToken = new JwtSecurityToken(expires: DateTime.Now.AddMinutes(15));
```