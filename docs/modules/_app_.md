**[lynx-framework](../README.md)**

> [Globals](../globals.md) / "app"

# Module: "app"

## Index

### Namespaces

* [\_\_global](_app_.__global.md)

### Classes

* [App](../classes/_app_.app.md)

### Variables

* [app](_app_.md#app)
* [flash](_app_.md#flash)
* [http](_app_.md#http)
* [routes](_app_.md#routes)
* [translations](_app_.md#translations)

### Functions

* [applyParametersToUrl](_app_.md#applyparameterstourl)
* [currentHost](_app_.md#currenthost)
* [date](_app_.md#date)
* [format](_app_.md#format)
* [getLanguageFromRequest](_app_.md#getlanguagefromrequest)
* [isProduction](_app_.md#isproduction)
* [old](_app_.md#old)
* [performTranslation](_app_.md#performtranslation)
* [resolvePath](_app_.md#resolvepath)
* [retrieveLanguage](_app_.md#retrievelanguage)
* [route](_app_.md#route)
* [translate](_app_.md#translate)

## Variables

### app

• `Let` **app**: [App](../classes/_app_.app.md)

*Defined in [lynx/app.ts:234](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L234)*

___

### flash

• `Const` **flash**: any = require('express-flash')

*Defined in [lynx/app.ts:13](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L13)*

___

### http

• `Const` **http**: any = require('http')

*Defined in [lynx/app.ts:3](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L3)*

___

### routes

• `Const` **routes**: any

*Defined in [lynx/app.ts:27](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L27)*

___

### translations

• `Const` **translations**: any

*Defined in [lynx/app.ts:26](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L26)*

## Functions

### applyParametersToUrl

▸ **applyParametersToUrl**(`url`: string, `parameters`: any): string

*Defined in [lynx/app.ts:140](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L140)*

Apply parameters to an URL. If a parameter is not found as path parameter,
it is added as query parameter.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`url` | string | the url to compile |
`parameters` | any | a plain object containing the parameters |

**Returns:** string

the compiled url

___

### currentHost

▸ **currentHost**(): string

*Defined in [lynx/app.ts:229](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L229)*

This function returns the current server url, with the used protocol and port.
This function is available as global function on nunjucks.

**Returns:** string

___

### date

▸ **date**(`d`: Date, `format?`: undefined \| string): string

*Defined in [lynx/app.ts:124](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L124)*

Implementation of the date filter using moment.
The default implementation uses the "lll" string format, resulting in
Feb 19, 2018 4:57 PM in English.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`d` | Date | the date to format |
`format?` | undefined \| string | the string to format the date, default to lll |

**Returns:** string

the formatted date

___

### format

▸ **format**(`val`: number, `decimal?`: number): string

*Defined in [lynx/app.ts:201](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L201)*

Implementation of the format filter function to format a float number.
By default, the number is formatted with 2 decimal numbers.

#### Parameters:

Name | Type | Default value | Description |
------ | ------ | ------ | ------ |
`val` | number | - | the number to format |
`decimal` | number | 2 | the number of decimal number |

**Returns:** string

the formatted number as a string

___

### getLanguageFromRequest

▸ **getLanguageFromRequest**(`req`: express.Request): string

*Defined in [lynx/app.ts:51](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L51)*

Retrieve the preferred language from an express request, using the accepts-languages
header value.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`req` | express.Request | the express request |

**Returns:** string

the two letter lower-cased language, or "*" (wildcard), or null

___

### isProduction

▸ **isProduction**(): boolean

*Defined in [lynx/app.ts:41](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L41)*

Utility function to check if we are in the production environment.

**Returns:** boolean

true if the NODE_ENV is set to "production", false otherwise

___

### old

▸ **old**(`name`: string, `defaultValue?`: any): string

*Defined in [lynx/app.ts:183](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L183)*

Implementation of the old filter function. This function returns the previous
value of the input form. Fallback to the defaultValue.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`name` | string | the name used in the form |
`defaultValue?` | any | a fallback value |

**Returns:** string

the previous value or defaultValue

___

### performTranslation

▸ **performTranslation**(`str`: string, `translations`: any): string

*Defined in [lynx/app.ts:102](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L102)*

#### Parameters:

Name | Type |
------ | ------ |
`str` | string |
`translations` | any |

**Returns:** string

___

### resolvePath

▸ **resolvePath**(`path`: string): string

*Defined in [lynx/app.ts:212](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L212)*

Implementation of the resolvePath global function. Using this function, it is
possible to refer to any views with a virtual folder containing all the available
views.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`path` | string | the virtual absolute path of the view |

**Returns:** string

the absolute path of the view if resolved, or the original path otherwise

___

### retrieveLanguage

▸ **retrieveLanguage**(`self`: any): string

*Defined in [lynx/app.ts:67](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L67)*

This function shall be called with the nunjucks environment as self parameter!
It retrieve the language of the current request, using the default
language set in the app as fallback.

#### Parameters:

Name | Type |
------ | ------ |
`self` | any |

**Returns:** string

___

### route

▸ **route**(`name`: string, `parameters?`: any): string

*Defined in [lynx/app.ts:168](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L168)*

Transform the route name to a URL and compile it with the given parameters.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`name` | string | the route name (or, eventually, the path) |
`parameters?` | any | a plain object containing the parameters |

**Returns:** string

the compiled url

___

### translate

▸ **translate**(`str`: string): string

*Defined in [lynx/app.ts:91](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/app.ts#L91)*

Implementation of the tr filer for the nunjucks engine.
It trying to understand the current language from the request. The fallback
uses the defaultLanguage set on the app.

#### Parameters:

Name | Type |
------ | ------ |
`str` | string |

**Returns:** string
