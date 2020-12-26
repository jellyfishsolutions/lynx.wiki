**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["base.middleware"](../modules/_base_middleware_.md) / BaseMiddleware

# Class: BaseMiddleware

This class defines the base middleware class. Any middleware should be extends
this abstract class, implementing the apply method.

## Hierarchy

* **BaseMiddleware**

  ↳ [UserAuthMiddleware](_middlewares_user_auth_middlewares_.userauthmiddleware.md)

## Index

### Constructors

* [constructor](_base_middleware_.basemiddleware.md#constructor)

### Properties

* [app](_base_middleware_.basemiddleware.md#app)

### Methods

* [apply](_base_middleware_.basemiddleware.md#apply)
* [error](_base_middleware_.basemiddleware.md#error)

## Constructors

### constructor

\+ **new BaseMiddleware**(`app`: [App](_app_.app.md)): [BaseMiddleware](_base_middleware_.basemiddleware.md)

*Defined in [lynx/base.middleware.ts:12](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.middleware.ts#L12)*

#### Parameters:

Name | Type |
------ | ------ |
`app` | [App](_app_.app.md) |

**Returns:** [BaseMiddleware](_base_middleware_.basemiddleware.md)

## Properties

### app

•  **app**: [App](_app_.app.md)

*Defined in [lynx/base.middleware.ts:12](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.middleware.ts#L12)*

## Methods

### apply

▸ `Abstract`**apply**(`req`: express.Request, `res`: express.Response): Promise<any\>

*Defined in [lynx/base.middleware.ts:39](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.middleware.ts#L39)*

This method is automatically executed by the framework.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`req` | express.Request | the standard express Request object |
`res` | express.Response | the standard express Response object |

**Returns:** Promise<any\>

to block the middlewares-controller chain, please return `BLOCK_CHAIN`

___

### error

▸ **error**(`status`: number, `message`: string): [StatusError](_status_error_.statuserror.md)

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
