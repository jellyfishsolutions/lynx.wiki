**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["app"](../modules/_app_.md) / App

# Class: App

The App class contains the initialization code for a Lynx application.

## Hierarchy

* **App**

## Index

### Constructors

* [constructor](_app_.app.md#constructor)

### Properties

* [\_config](_app_.app.md#_config)
* [\_errorController](_app_.app.md#_errorcontroller)
* [\_mailClient](_app_.app.md#_mailclient)
* [\_modules](_app_.app.md#_modules)
* [\_nunjucksEnvironment](_app_.app.md#_nunjucksenvironment)
* [\_templateMap](_app_.app.md#_templatemap)
* [\_upload](_app_.app.md#_upload)
* [apiResponseWrapper](_app_.app.md#apiresponsewrapper)
* [express](_app_.app.md#express)
* [httpServer](_app_.app.md#httpserver)

### Accessors

* [config](_app_.app.md#config)
* [customErrorController](_app_.app.md#customerrorcontroller)
* [mailClient](_app_.app.md#mailclient)
* [nunjucksEnvironment](_app_.app.md#nunjucksenvironment)
* [templateMap](_app_.app.md#templatemap)
* [upload](_app_.app.md#upload)

### Methods

* [executeMigrations](_app_.app.md#executemigrations)
* [generateTemplateMap](_app_.app.md#generatetemplatemap)
* [generateTokenForUser](_app_.app.md#generatetokenforuser)
* [loadControllers](_app_.app.md#loadcontrollers)
* [loadMiddlewares](_app_.app.md#loadmiddlewares)
* [loadTemplating](_app_.app.md#loadtemplating)
* [loadTranslations](_app_.app.md#loadtranslations)
* [recursiveExecuteMigrations](_app_.app.md#recursiveexecutemigrations)
* [recursiveGenerateTemplateMap](_app_.app.md#recursivegeneratetemplatemap)
* [route](_app_.app.md#route)
* [startServer](_app_.app.md#startserver)
* [translate](_app_.app.md#translate)

## Constructors

### constructor

\+ **new App**(`config`: [Config](../interfaces/_config_.config.md), `modules?`: [BaseModule](_base_module_.basemodule.md)[]): [App](_app_.app.md)

*Defined in [lynx/app.ts:278](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L278)*

#### Parameters:

Name | Type |
------ | ------ |
`config` | [Config](../interfaces/_config_.config.md) |
`modules?` | [BaseModule](_base_module_.basemodule.md)[] |

**Returns:** [App](_app_.app.md)

## Properties

### \_config

• `Private` `Readonly` **\_config**: [Config](../interfaces/_config_.config.md)

*Defined in [lynx/app.ts:242](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L242)*

___

### \_errorController

• `Private` **\_errorController**: [ErrorController](_error_controller_.errorcontroller.md)

*Defined in [lynx/app.ts:247](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L247)*

___

### \_mailClient

• `Private` **\_mailClient**: [MailClient](../interfaces/_mail_client_.mailclient.md)

*Defined in [lynx/app.ts:249](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L249)*

___

### \_modules

• `Private` **\_modules**: Set<[BaseModule](_base_module_.basemodule.md)\> = new Set()

*Defined in [lynx/app.ts:246](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L246)*

___

### \_nunjucksEnvironment

• `Private` `Readonly` **\_nunjucksEnvironment**: Environment

*Defined in [lynx/app.ts:243](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L243)*

___

### \_templateMap

• `Private` **\_templateMap**: any

*Defined in [lynx/app.ts:245](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L245)*

___

### \_upload

• `Private` `Readonly` **\_upload**: Instance

*Defined in [lynx/app.ts:244](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L244)*

___

### apiResponseWrapper

•  **apiResponseWrapper**: [APIResponseWrapper](../interfaces/_api_response_wrapper_.apiresponsewrapper.md) = new DefaultAPIResponseWrapper()

*Defined in [lynx/app.ts:248](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L248)*

___

### express

•  **express**: Express

*Defined in [lynx/app.ts:240](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L240)*

___

### httpServer

•  **httpServer**: any

*Defined in [lynx/app.ts:241](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L241)*

## Accessors

### config

• get **config**(): [Config](../interfaces/_config_.config.md)

*Defined in [lynx/app.ts:251](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L251)*

**Returns:** [Config](../interfaces/_config_.config.md)

___

### customErrorController

• set **customErrorController**(`ctrl`: [ErrorController](_error_controller_.errorcontroller.md)): void

*Defined in [lynx/app.ts:276](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L276)*

This property allow the customization of the standard error controller.
You need to create the controller using its standard constructor:
new MyCustomErrorController(app)

#### Parameters:

Name | Type |
------ | ------ |
`ctrl` | [ErrorController](_error_controller_.errorcontroller.md) |

**Returns:** void

___

### mailClient

• get **mailClient**(): [MailClient](../interfaces/_mail_client_.mailclient.md)

*Defined in [lynx/app.ts:267](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L267)*

**Returns:** [MailClient](../interfaces/_mail_client_.mailclient.md)

___

### nunjucksEnvironment

• get **nunjucksEnvironment**(): Environment

*Defined in [lynx/app.ts:259](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L259)*

**Returns:** Environment

___

### templateMap

• get **templateMap**(): any

*Defined in [lynx/app.ts:255](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L255)*

**Returns:** any

___

### upload

• get **upload**(): Instance

*Defined in [lynx/app.ts:263](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L263)*

**Returns:** Instance

## Methods

### executeMigrations

▸ **executeMigrations**(): Promise<void\>

*Defined in [lynx/app.ts:499](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L499)*

 This method will execute the migrations.
 By default, this method will be executed automatically during the app
 startup. In some scenario, like hight-scalability, this behaviour could
 be unwanted. Thus, it is possibly otherwise to explicitly call this method
 in some other way (for example, connecting it to a standard http route).

**Returns:** Promise<void\>

___

### generateTemplateMap

▸ `Private`**generateTemplateMap**(`paths`: string[]): void

*Defined in [lynx/app.ts:438](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L438)*

#### Parameters:

Name | Type |
------ | ------ |
`paths` | string[] |

**Returns:** void

___

### generateTokenForUser

▸ **generateTokenForUser**(`user`: [User](_entities_user_entity_.user.md)): string

*Defined in [lynx/app.ts:646](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L646)*

#### Parameters:

Name | Type |
------ | ------ |
`user` | [User](_entities_user_entity_.user.md) |

**Returns:** string

___

### loadControllers

▸ `Private`**loadControllers**(`path`: string): void

*Defined in [lynx/app.ts:553](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L553)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |

**Returns:** void

___

### loadMiddlewares

▸ `Private`**loadMiddlewares**(`path`: string): void

*Defined in [lynx/app.ts:528](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L528)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |

**Returns:** void

___

### loadTemplating

▸ `Private`**loadTemplating**(`path`: string): void

*Defined in [lynx/app.ts:574](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L574)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |

**Returns:** void

___

### loadTranslations

▸ `Private`**loadTranslations**(`paths`: string[]): void

*Defined in [lynx/app.ts:505](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L505)*

#### Parameters:

Name | Type |
------ | ------ |
`paths` | string[] |

**Returns:** void

___

### recursiveExecuteMigrations

▸ `Private`**recursiveExecuteMigrations**(`path`: string): Promise<void\>

*Defined in [lynx/app.ts:445](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L445)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |

**Returns:** Promise<void\>

___

### recursiveGenerateTemplateMap

▸ `Private`**recursiveGenerateTemplateMap**(`path`: string, `currentPath`: string): void

*Defined in [lynx/app.ts:422](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L422)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |
`currentPath` | string |

**Returns:** void

___

### route

▸ **route**(`name`: string, `parameters?`: any): string

*Defined in [lynx/app.ts:629](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L629)*

#### Parameters:

Name | Type |
------ | ------ |
`name` | string |
`parameters?` | any |

**Returns:** string

___

### startServer

▸ **startServer**(`port`: number): void

*Defined in [lynx/app.ts:590](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L590)*

#### Parameters:

Name | Type |
------ | ------ |
`port` | number |

**Returns:** void

___

### translate

▸ **translate**(`str`: string, `req`: express.Request): string

*Defined in [lynx/app.ts:633](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L633)*

#### Parameters:

Name | Type |
------ | ------ |
`str` | string |
`req` | express.Request |

**Returns:** string
