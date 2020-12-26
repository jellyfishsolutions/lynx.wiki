**[lynx-framework](../README.md)**

> [Globals](../globals.md) / "libs/jwt"

# Module: "libs/jwt"

## Index

### Functions

* [verifyJwtToken](_libs_jwt_.md#verifyjwttoken)

## Functions

### verifyJwtToken

▸ **verifyJwtToken**(`token`: string, `secret`: string): Promise<unknown\>

*Defined in [lynx/libs/jwt.ts:9](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/libs/jwt.ts#L9)*

Token verification. It wraps the jsonwebtoken library

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`token` | string | the token to verify and decode |
`secret` | string | - |

**Returns:** Promise<unknown\>

the decoded token, or an error.
