**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["middlewares/user-auth.middlewares"](../modules/_middlewares_user_auth_middlewares_.md) / UserAuthMiddleware

# Class: UserAuthMiddleware

Default middleware to enable user authentication.
This middleware supports both session and token authorization.
The should be injected as the HTTP header "Authorization" and prefixed with "Bearer".
This middleware retrieve the user from the DB, and adds an user property to the
standard Express request.

## Hierarchy

* [BaseMiddleware](_base_middleware_.basemiddleware.md)

  ↳ **UserAuthMiddleware**

## Index

### Constructors

* [constructor](_middlewares_user_auth_middlewares_.userauthmiddleware.md#constructor)

### Properties

* [app](_middlewares_user_auth_middlewares_.userauthmiddleware.md#app)

### Methods

* [apply](_middlewares_user_auth_middlewares_.userauthmiddleware.md#apply)
* [error](_middlewares_user_auth_middlewares_.userauthmiddleware.md#error)

## Constructors

### constructor

\+ **new UserAuthMiddleware**(`app`: [App](_app_.app.md)): [UserAuthMiddleware](_middlewares_user_auth_middlewares_.userauthmiddleware.md)

*Overrides [BaseMiddleware](_base_middleware_.basemiddleware.md).[constructor](_base_middleware_.basemiddleware.md#constructor)*

*Defined in [lynx/middlewares/user-auth.middlewares.ts:19](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/middlewares/user-auth.middlewares.ts#L19)*

#### Parameters:

Name | Type |
------ | ------ |
`app` | [App](_app_.app.md) |

**Returns:** [UserAuthMiddleware](_middlewares_user_auth_middlewares_.userauthmiddleware.md)

## Properties

### app

•  **app**: [App](_app_.app.md)

*Inherited from [BaseMiddleware](_base_middleware_.basemiddleware.md).[app](_base_middleware_.basemiddleware.md#app)*

*Defined in [lynx/base.middleware.ts:12](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.middleware.ts#L12)*

## Methods

### apply

▸ **apply**(`req`: express.Request, `_`: express.Response): Promise<void\>

*Overrides [BaseMiddleware](_base_middleware_.basemiddleware.md).[apply](_base_middleware_.basemiddleware.md#apply)*

*Defined in [lynx/middlewares/user-auth.middlewares.ts:24](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/middlewares/user-auth.middlewares.ts#L24)*

#### Parameters:

Name | Type |
------ | ------ |
`req` | express.Request |
`_` | express.Response |

**Returns:** Promise<void\>

___

### error

▸ **error**(`status`: number, `message`: string): [StatusError](_status_error_.statuserror.md)

*Inherited from [BaseMiddleware](_base_middleware_.basemiddleware.md).[error](_base_middleware_.basemiddleware.md#error)*

*Defined in [lynx/base.middleware.ts:27](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.middleware.ts#L27)*

Utility method to generate an error with a status code.
This method should be used instead of the usual throw new Error(msg).
In this way, a proper HTTP status code can be used (for example, 404 or 500),
instead of the default 400.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`status` | number | the http status code to return |
`message` | string | the error message |

**Returns:** [StatusError](_status_error_.statuserror.md)

a new @type StatusError object
