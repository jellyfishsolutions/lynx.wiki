**[lynx-framework](../README.md)**

> [Globals](../globals.md) / "decorators"

# Module: "decorators"

## Index

### Interfaces

* [LynxControllerMetadata](../interfaces/_decorators_.lynxcontrollermetadata.md)
* [LynxRouteBody](../interfaces/_decorators_.lynxroutebody.md)
* [LynxRouteMetadata](../interfaces/_decorators_.lynxroutemetadata.md)

### Variables

* [routes](_decorators_.md#routes)

### Functions

* [API](_decorators_.md#api)
* [AsyncVerify](_decorators_.md#asyncverify)
* [Body](_decorators_.md#body)
* [DELETE](_decorators_.md#delete)
* [GET](_decorators_.md#get)
* [IsDisabledOn](_decorators_.md#isdisabledon)
* [Middleware](_decorators_.md#middleware)
* [MultipartForm](_decorators_.md#multipartform)
* [Name](_decorators_.md#name)
* [PATCH](_decorators_.md#patch)
* [POST](_decorators_.md#post)
* [PUT](_decorators_.md#put)
* [Route](_decorators_.md#route)
* [Verify](_decorators_.md#verify)
* [setApi](_decorators_.md#setapi)
* [setAsyncVerify](_decorators_.md#setasyncverify)
* [setBody](_decorators_.md#setbody)
* [setIsDisabledOn](_decorators_.md#setisdisabledon)
* [setMultipartForm](_decorators_.md#setmultipartform)
* [setName](_decorators_.md#setname)
* [setTarget](_decorators_.md#settarget)
* [setVerify](_decorators_.md#setverify)

## Variables

### routes

• `Let` **routes**: [LynxRouteMetadata](../interfaces/_decorators_.lynxroutemetadata.md)[] = []

*Defined in [lynx/decorators.ts:25](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L25)*

## Functions

### API

▸ **API**(): (Anonymous function)

*Defined in [lynx/decorators.ts:157](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L157)*

Set the decorated method to an API endpoints.
In this way, the returned value of the method will be encapsulated in a
standard API envelope and serialized to JSON using the Lynx serialization system.

**Returns:** (Anonymous function)

___

### AsyncVerify

▸ **AsyncVerify**(`func`: Function): (Anonymous function)

*Defined in [lynx/decorators.ts:205](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L205)*

Add to the decorated method a verification function that will be executed
BEFORE the route. The function must NOT be an async function, and it shell
return a boolean value. If true is returned, the method is then executed.
This method is fundamental to implement authorization to a single endpoint.
NOTE: this is the async version of the Verify decorator.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`func` | Function | the verification function to be executed. It MUST BE an async function, and return a boolean value.  |

**Returns:** (Anonymous function)

___

### Body

▸ **Body**(`name`: string, `schema`: any): (Anonymous function)

*Defined in [lynx/decorators.ts:146](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L146)*

Add to the decorated method a body to be injected. The body will be validated
using the specified schema.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`name` | string | the name of the argument in the method to map the body |
`schema` | any | a JOI schema to validate the body object  |

**Returns:** (Anonymous function)

___

### DELETE

▸ **DELETE**(`path`: string): (Anonymous function)

*Defined in [lynx/decorators.ts:124](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L124)*

Set the decorated method to a DELETE endpoint with the specified path.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`path` | string | the endpoint path  |

**Returns:** (Anonymous function)

___

### GET

▸ **GET**(`path`: string): (Anonymous function)

*Defined in [lynx/decorators.ts:94](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L94)*

Set the decorated method to a GET endpoint with the specified path.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`path` | string | the endpoint path  |

**Returns:** (Anonymous function)

___

### IsDisabledOn

▸ **IsDisabledOn**(`func`: Function): (Anonymous function)

*Defined in [lynx/decorators.ts:217](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L217)*

Add to the decorated method a "disabled" function, that is verified at startup
time. If the function return a truly value, the decorated method is not registered
as an endpoint.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`func` | Function | the disabling function to be executed. It shall return a boolean value.  |

**Returns:** (Anonymous function)

___

### Middleware

▸ **Middleware**(`path`: string): (Anonymous function)

*Defined in [lynx/decorators.ts:227](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L227)*

Add to the decorated class a path to be executed as middleware.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`path` | string | the endpoint path  |

**Returns:** (Anonymous function)

___

### MultipartForm

▸ **MultipartForm**(): (Anonymous function)

*Defined in [lynx/decorators.ts:166](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L166)*

Set the decorated method to accept MultipartForm requested.

**Returns:** (Anonymous function)

___

### Name

▸ **Name**(`name`: string): (Anonymous function)

*Defined in [lynx/decorators.ts:177](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L177)*

Add to the decorated method a route name, in order to easely generate redirect
or, more general, the execution of the `route` method.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`name` | string | the name of the route  |

**Returns:** (Anonymous function)

___

### PATCH

▸ **PATCH**(`path`: string): (Anonymous function)

*Defined in [lynx/decorators.ts:134](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L134)*

Set the decorated method to a PATH endpoint with the specified path.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`path` | string | the endpoint path  |

**Returns:** (Anonymous function)

___

### POST

▸ **POST**(`path`: string): (Anonymous function)

*Defined in [lynx/decorators.ts:104](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L104)*

Set the decorated method to a POST endpoint with the specified path.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`path` | string | the endpoint path  |

**Returns:** (Anonymous function)

___

### PUT

▸ **PUT**(`path`: string): (Anonymous function)

*Defined in [lynx/decorators.ts:114](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L114)*

Set the decorated method to a PUT endpoint with the specified path.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`path` | string | the endpoint path  |

**Returns:** (Anonymous function)

___

### Route

▸ **Route**(`path`: string): (Anonymous function)

*Defined in [lynx/decorators.ts:31](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L31)*

Decorator to set the base route of a controller.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`path` | string | the route path for the controller.  |

**Returns:** (Anonymous function)

___

### Verify

▸ **Verify**(`func`: Function): (Anonymous function)

*Defined in [lynx/decorators.ts:191](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L191)*

Add to the decorated method a verification function that will be executed
BEFORE the route. The function must NOT be an async function, and it shell
return a boolean value. If true is returned, the method is then executed.
This method is fundamental to implement authorization to a single endpoint.
NOTE: this is the sync version of the AsyncVerify decorator.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`func` | Function | the verification function to be executed. It must NOT be an async function, and return a boolean value.  |

**Returns:** (Anonymous function)

___

### setApi

▸ **setApi**(`_`: any): void

*Defined in [lynx/decorators.ts:60](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L60)*

#### Parameters:

Name | Type |
------ | ------ |
`_` | any |

**Returns:** void

___

### setAsyncVerify

▸ **setAsyncVerify**(`_`: any, `func`: Function): void

*Defined in [lynx/decorators.ts:80](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L80)*

#### Parameters:

Name | Type |
------ | ------ |
`_` | any |
`func` | Function |

**Returns:** void

___

### setBody

▸ **setBody**(`_`: any, `name`: string, `schema`: any): void

*Defined in [lynx/decorators.ts:52](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L52)*

#### Parameters:

Name | Type |
------ | ------ |
`_` | any |
`name` | string |
`schema` | any |

**Returns:** void

___

### setIsDisabledOn

▸ **setIsDisabledOn**(`_`: any, `func`: Function): void

*Defined in [lynx/decorators.ts:85](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L85)*

#### Parameters:

Name | Type |
------ | ------ |
`_` | any |
`func` | Function |

**Returns:** void

___

### setMultipartForm

▸ **setMultipartForm**(`_`: any): void

*Defined in [lynx/decorators.ts:65](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L65)*

#### Parameters:

Name | Type |
------ | ------ |
`_` | any |

**Returns:** void

___

### setName

▸ **setName**(`name`: string): void

*Defined in [lynx/decorators.ts:70](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L70)*

#### Parameters:

Name | Type |
------ | ------ |
`name` | string |

**Returns:** void

___

### setTarget

▸ **setTarget**(`_`: any, `type`: [HttpVerb](../enums/_http_verb_.httpverb.md), `path`: string, `method`: any): void

*Defined in [lynx/decorators.ts:39](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L39)*

#### Parameters:

Name | Type |
------ | ------ |
`_` | any |
`type` | [HttpVerb](../enums/_http_verb_.httpverb.md) |
`path` | string |
`method` | any |

**Returns:** void

___

### setVerify

▸ **setVerify**(`_`: any, `func`: Function): void

*Defined in [lynx/decorators.ts:75](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/decorators.ts#L75)*

#### Parameters:

Name | Type |
------ | ------ |
`_` | any |
`func` | Function |

**Returns:** void
