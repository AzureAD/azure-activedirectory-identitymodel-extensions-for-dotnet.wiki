DateTime values used by this library are expected to be in UTC. If a DateTime is not in UTC, it will be converted to UTC.

For example, when creating a token using `JsonWebTokenHandler.CreateToken(SecurityTokenDescriptor tokenDescriptor)`, the DateTime properties on the `SecurityTokenDescriptor` (`Expires`, `IssuedAt`, and `NotBefore`) will all be converted to UTC during the token creation process.

A Claim created from a JSON datetime string, represented in format defined by the ISO 8061, will have _ClaimValueTypes.DateTime_ as a value type.

A Claim created from a JSON datetime string, represented in formats other than the format defined by the ISO 8061, will have _ClaimValueTypes.String_ as a value type.