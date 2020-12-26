**[lynx-framework](../README.md)**

> [Globals](../globals.md) / "verifiers"

# Module: "verifiers"

## Index

### Functions

* [authUser](_verifiers_.md#authuser)
* [isStaffOrGreater](_verifiers_.md#isstafforgreater)
* [notAuthUser](_verifiers_.md#notauthuser)

## Functions

### authUser

▸ **authUser**(`req`: [Request](../interfaces/_request_.request.md), `_`: express.Response): boolean

*Defined in [lynx/verifiers.ts:13](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/verifiers.ts#L13)*

Verify that the user is authenticated.

#### Parameters:

Name | Type |
------ | ------ |
`req` | [Request](../interfaces/_request_.request.md) |
`_` | express.Response |

**Returns:** boolean

___

### isStaffOrGreater

▸ **isStaffOrGreater**(`req`: [Request](../interfaces/_request_.request.md), `res`: express.Response): boolean

*Defined in [lynx/verifiers.ts:30](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/verifiers.ts#L30)*

Verify that the user is logged and that is at least a Staff member.

#### Parameters:

Name | Type |
------ | ------ |
`req` | [Request](../interfaces/_request_.request.md) |
`res` | express.Response |

**Returns:** boolean

___

### notAuthUser

▸ **notAuthUser**(`req`: [Request](../interfaces/_request_.request.md), `res`: express.Response): boolean

*Defined in [lynx/verifiers.ts:23](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/verifiers.ts#L23)*

Verify that the user is NOT authenticated.

#### Parameters:

Name | Type |
------ | ------ |
`req` | [Request](../interfaces/_request_.request.md) |
`res` | express.Response |

**Returns:** boolean
