**[lynx-framework](../README.md)**

> [Globals](../globals.md) / "express-generator"

# Module: "express-generator"

## Index

### Functions

* [generateMiddlewareCallback](_express_generator_.md#generatemiddlewarecallback)
* [generateMiddlewares](_express_generator_.md#generatemiddlewares)
* [generateRouter](_express_generator_.md#generaterouter)
* [generateStandardCallback](_express_generator_.md#generatestandardcallback)
* [retrieveArgumentsNamesFromRoute](_express_generator_.md#retrieveargumentsnamesfromroute)
* [useController](_express_generator_.md#usecontroller)
* [useMiddleware](_express_generator_.md#usemiddleware)

## Functions

### generateMiddlewareCallback

▸ **generateMiddlewareCallback**(`middleware`: [BaseMiddleware](../classes/_base_middleware_.basemiddleware.md)): (Anonymous function)

*Defined in [lynx/express-generator.ts:201](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/express-generator.ts#L201)*

#### Parameters:

Name | Type |
------ | ------ |
`middleware` | [BaseMiddleware](../classes/_base_middleware_.basemiddleware.md) |

**Returns:** (Anonymous function)

___

### generateMiddlewares

▸ **generateMiddlewares**(`app`: [App](../classes/_app_.app.md), `middleware`: [BaseMiddleware](../classes/_base_middleware_.basemiddleware.md), `path`: string): void

*Defined in [lynx/express-generator.ts:230](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/express-generator.ts#L230)*

#### Parameters:

Name | Type |
------ | ------ |
`app` | [App](../classes/_app_.app.md) |
`middleware` | [BaseMiddleware](../classes/_base_middleware_.basemiddleware.md) |
`path` | string |

**Returns:** void

___

### generateRouter

▸ **generateRouter**(`app`: [App](../classes/_app_.app.md), `controller`: any, `originalController`: [LynxControllerMetadata](../interfaces/_decorators_.lynxcontrollermetadata.md), `routes`: any): express.Router

*Defined in [lynx/express-generator.ts:123](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/express-generator.ts#L123)*

#### Parameters:

Name | Type |
------ | ------ |
`app` | [App](../classes/_app_.app.md) |
`controller` | any |
`originalController` | [LynxControllerMetadata](../interfaces/_decorators_.lynxcontrollermetadata.md) |
`routes` | any |

**Returns:** express.Router

___

### generateStandardCallback

▸ **generateStandardCallback**(`controller`: any, `route`: [LynxRouteMetadata](../interfaces/_decorators_.lynxroutemetadata.md), `app`: [App](../classes/_app_.app.md)): (Anonymous function)

*Defined in [lynx/express-generator.ts:27](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/express-generator.ts#L27)*

#### Parameters:

Name | Type |
------ | ------ |
`controller` | any |
`route` | [LynxRouteMetadata](../interfaces/_decorators_.lynxroutemetadata.md) |
`app` | [App](../classes/_app_.app.md) |

**Returns:** (Anonymous function)

___

### retrieveArgumentsNamesFromRoute

▸ **retrieveArgumentsNamesFromRoute**(`path`: string): string[]

*Defined in [lynx/express-generator.ts:11](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/express-generator.ts#L11)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |

**Returns:** string[]

___

### useController

▸ **useController**(`app`: [App](../classes/_app_.app.md), `Controller`: [LynxControllerMetadata](../interfaces/_decorators_.lynxcontrollermetadata.md), `routes`: any): void

*Defined in [lynx/express-generator.ts:183](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/express-generator.ts#L183)*

#### Parameters:

Name | Type |
------ | ------ |
`app` | [App](../classes/_app_.app.md) |
`Controller` | [LynxControllerMetadata](../interfaces/_decorators_.lynxcontrollermetadata.md) |
`routes` | any |

**Returns:** void

___

### useMiddleware

▸ **useMiddleware**(`app`: [App](../classes/_app_.app.md), `Middleware`: any): void

*Defined in [lynx/express-generator.ts:239](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/express-generator.ts#L239)*

#### Parameters:

Name | Type |
------ | ------ |
`app` | [App](../classes/_app_.app.md) |
`Middleware` | any |

**Returns:** void
