**[lynx-framework](../README.md)**

> [Globals](../globals.md) / "libs/users"

# Module: "libs/users"

## Index

### Enumerations

* [UserErrors](../enums/_libs_users_.usererrors.md)

### Functions

* [createUserSession](_libs_users_.md#createusersession)
* [destroyUserSession](_libs_users_.md#destroyusersession)
* [generatePassword](_libs_users_.md#generatepassword)
* [hashPassword](_libs_users_.md#hashpassword)
* [performLogin](_libs_users_.md#performlogin)
* [retrieveUserFromSession](_libs_users_.md#retrieveuserfromsession)
* [verifyPassword](_libs_users_.md#verifypassword)

## Functions

### createUserSession

▸ **createUserSession**(`req`: Request, `user`: [User](../classes/_entities_user_entity_.user.md)): void

*Defined in [lynx/libs/users.ts:76](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/libs/users.ts#L76)*

Create a new cookie-based session for the user.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`req` | Request | the standard Express session |
`user` | [User](../classes/_entities_user_entity_.user.md) | the logged-in user  |

**Returns:** void

___

### destroyUserSession

▸ **destroyUserSession**(`req`: Request): void

*Defined in [lynx/libs/users.ts:84](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/libs/users.ts#L84)*

Destoy (if any) the current user session.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`req` | Request | the standard Express session  |

**Returns:** void

___

### generatePassword

▸ **generatePassword**(): string

*Defined in [lynx/libs/users.ts:39](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/libs/users.ts#L39)*

Generate a new text plain password

**Returns:** string

a new generated password

___

### hashPassword

▸ **hashPassword**(`plainPassword`: string): Promise<string\>

*Defined in [lynx/libs/users.ts:17](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/libs/users.ts#L17)*

Encrypt a plain password. This method support async/await.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`plainPassword` | string | the original plain text password |

**Returns:** Promise<string\>

a promise with the ecrypted password

___

### performLogin

▸ **performLogin**(`email`: string, `password`: string): Promise<[User](../classes/_entities_user_entity_.user.md) \| [UserErrors](../enums/_libs_users_.usererrors.md)\>

*Defined in [lynx/libs/users.ts:57](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/libs/users.ts#L57)*

Execute the login of a user, using the standard User Entity.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`email` | string | the user email |
`password` | string | the plain text password |

**Returns:** Promise<[User](../classes/_entities_user_entity_.user.md) \| [UserErrors](../enums/_libs_users_.usererrors.md)\>

a promise, with an error if somethink goes wrong, or the user if the login was successul

___

### retrieveUserFromSession

▸ **retrieveUserFromSession**(`req`: Request): Promise<[User](../classes/_entities_user_entity_.user.md) \| undefined\>

*Defined in [lynx/libs/users.ts:93](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/libs/users.ts#L93)*

Retrieve the user from the current session

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`req` | Request | the standard Express session |

**Returns:** Promise<[User](../classes/_entities_user_entity_.user.md) \| undefined\>

a promise, with the user if logged, or undefined

___

### verifyPassword

▸ **verifyPassword**(`plainPassword`: string, `hashPassword`: string): Promise<boolean\>

*Defined in [lynx/libs/users.ts:28](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/libs/users.ts#L28)*

Verify that a plain password match with an encrypted hashPassword.
This method support async/await

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`plainPassword` | string | the plain text password |
`hashPassword` | string | the encrypted (or hashed) password |

**Returns:** Promise<boolean\>

a promise, true if the two passwords match, false otherwise
