**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["config"](../modules/_config_.md) / ConfigBuilder

# Class: ConfigBuilder

## Hierarchy

* **ConfigBuilder**

## Index

### Constructors

* [constructor](_config_.configbuilder.md#constructor)

### Properties

* [config](_config_.configbuilder.md#config)

### Methods

* [build](_config_.configbuilder.md#build)
* [disableDB](_config_.configbuilder.md#disabledb)
* [disableGraphQL](_config_.configbuilder.md#disablegraphql)
* [disableMigration](_config_.configbuilder.md#disablemigration)
* [enableCachingImages](_config_.configbuilder.md#enablecachingimages)
* [enableMigration](_config_.configbuilder.md#enablemigration)
* [enableOnlyModulesMode](_config_.configbuilder.md#enableonlymodulesmode)
* [setCachePath](_config_.configbuilder.md#setcachepath)
* [setControllersFolders](_config_.configbuilder.md#setcontrollersfolders)
* [setCustomUserEntity](_config_.configbuilder.md#setcustomuserentity)
* [setDatabase](_config_.configbuilder.md#setdatabase)
* [setDatabaseHost](_config_.configbuilder.md#setdatabasehost)
* [setDatabaseLogin](_config_.configbuilder.md#setdatabaselogin)
* [setDatabasePort](_config_.configbuilder.md#setdatabaseport)
* [setDatabaseType](_config_.configbuilder.md#setdatabasetype)
* [setDefaultLanguage](_config_.configbuilder.md#setdefaultlanguage)
* [setEntitiesFolders](_config_.configbuilder.md#setentitiesfolders)
* [setJsonLimit](_config_.configbuilder.md#setjsonlimit)
* [setMailClientFactoryConstructor](_config_.configbuilder.md#setmailclientfactoryconstructor)
* [setMailerAuth](_config_.configbuilder.md#setmailerauth)
* [setMailerSender](_config_.configbuilder.md#setmailersender)
* [setMailerServer](_config_.configbuilder.md#setmailerserver)
* [setMiddlewaresFolders](_config_.configbuilder.md#setmiddlewaresfolders)
* [setMigrationsFolders](_config_.configbuilder.md#setmigrationsfolders)
* [setOnDatabaseInit](_config_.configbuilder.md#setondatabaseinit)
* [setPublicFolders](_config_.configbuilder.md#setpublicfolders)
* [setSessionSecret](_config_.configbuilder.md#setsessionsecret)
* [setSessionStore](_config_.configbuilder.md#setsessionstore)
* [setTokenSecret](_config_.configbuilder.md#settokensecret)
* [setTranslationFolders](_config_.configbuilder.md#settranslationfolders)
* [setUFS](_config_.configbuilder.md#setufs)
* [setUploadPath](_config_.configbuilder.md#setuploadpath)
* [setViewFolders](_config_.configbuilder.md#setviewfolders)

## Constructors

### constructor

\+ **new ConfigBuilder**(`basePath`: string, `legacyMode?`: boolean): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:53](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L53)*

Create a new configuration builder

#### Parameters:

Name | Type | Default value | Description |
------ | ------ | ------ | ------ |
`basePath` | string | - | the current base path of the application |
`legacyMode` | boolean | true | enable or disable the legacy mode (default: true)  |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

## Properties

### config

• `Private` **config**: [Config](../interfaces/_config_.config.md)

*Defined in [lynx/config.ts:53](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L53)*

## Methods

### build

▸ **build**(): [Config](../interfaces/_config_.config.md)

*Defined in [lynx/config.ts:294](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L294)*

**Returns:** [Config](../interfaces/_config_.config.md)

___

### disableDB

▸ **disableDB**(): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:213](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L213)*

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### disableGraphQL

▸ **disableGraphQL**(): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:228](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L228)*

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### disableMigration

▸ **disableMigration**(): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:218](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L218)*

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### enableCachingImages

▸ **enableCachingImages**(): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:284](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L284)*

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### enableMigration

▸ **enableMigration**(): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:223](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L223)*

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### enableOnlyModulesMode

▸ **enableOnlyModulesMode**(): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:289](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L289)*

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setCachePath

▸ **setCachePath**(`path`: string): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:167](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L167)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setControllersFolders

▸ **setControllersFolders**(`folders`: string[]): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:137](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L137)*

#### Parameters:

Name | Type |
------ | ------ |
`folders` | string[] |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setCustomUserEntity

▸ **setCustomUserEntity**(`hasCustom`: boolean): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:264](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L264)*

#### Parameters:

Name | Type |
------ | ------ |
`hasCustom` | boolean |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setDatabase

▸ **setDatabase**(`database`: string): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:207](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L207)*

#### Parameters:

Name | Type |
------ | ------ |
`database` | string |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setDatabaseHost

▸ **setDatabaseHost**(`host`: string): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:188](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L188)*

#### Parameters:

Name | Type |
------ | ------ |
`host` | string |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setDatabaseLogin

▸ **setDatabaseLogin**(`username`: string, `password`: string): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:200](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L200)*

#### Parameters:

Name | Type |
------ | ------ |
`username` | string |
`password` | string |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setDatabasePort

▸ **setDatabasePort**(`port`: number): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:194](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L194)*

#### Parameters:

Name | Type |
------ | ------ |
`port` | number |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setDatabaseType

▸ **setDatabaseType**(`type`: string): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:182](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L182)*

#### Parameters:

Name | Type |
------ | ------ |
`type` | string |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setDefaultLanguage

▸ **setDefaultLanguage**(`language`: string): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:172](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L172)*

#### Parameters:

Name | Type |
------ | ------ |
`language` | string |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setEntitiesFolders

▸ **setEntitiesFolders**(`folders`: string[]): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:177](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L177)*

#### Parameters:

Name | Type |
------ | ------ |
`folders` | string[] |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setJsonLimit

▸ **setJsonLimit**(`limit`: string): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:269](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L269)*

#### Parameters:

Name | Type |
------ | ------ |
`limit` | string |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setMailClientFactoryConstructor

▸ **setMailClientFactoryConstructor**(`fn`: () => [MailClient](../interfaces/_mail_client_.mailclient.md)): this

*Defined in [lynx/config.ts:259](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L259)*

Set a different method to istantiace a mailer client.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`fn` | () => [MailClient](../interfaces/_mail_client_.mailclient.md) | a function that istantiate a `MailClient` object  |

**Returns:** this

___

### setMailerAuth

▸ **setMailerAuth**(`user`: string, `password`: string): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:238](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L238)*

#### Parameters:

Name | Type |
------ | ------ |
`user` | string |
`password` | string |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setMailerSender

▸ **setMailerSender**(`address`: string): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:233](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L233)*

#### Parameters:

Name | Type |
------ | ------ |
`address` | string |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setMailerServer

▸ **setMailerServer**(`host`: string, `port`: number, `secure`: boolean): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:244](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L244)*

#### Parameters:

Name | Type |
------ | ------ |
`host` | string |
`port` | number |
`secure` | boolean |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setMiddlewaresFolders

▸ **setMiddlewaresFolders**(`folders`: string[]): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:132](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L132)*

#### Parameters:

Name | Type |
------ | ------ |
`folders` | string[] |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setMigrationsFolders

▸ **setMigrationsFolders**(`folders`: string[]): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:142](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L142)*

#### Parameters:

Name | Type |
------ | ------ |
`folders` | string[] |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setOnDatabaseInit

▸ **setOnDatabaseInit**(`cb`: () => void): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:279](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L279)*

#### Parameters:

Name | Type |
------ | ------ |
`cb` | () => void |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setPublicFolders

▸ **setPublicFolders**(`folders`: string[]): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:117](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L117)*

#### Parameters:

Name | Type |
------ | ------ |
`folders` | string[] |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setSessionSecret

▸ **setSessionSecret**(`secret`: string): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:147](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L147)*

#### Parameters:

Name | Type |
------ | ------ |
`secret` | string |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setSessionStore

▸ **setSessionStore**(`store`: any): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:157](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L157)*

#### Parameters:

Name | Type |
------ | ------ |
`store` | any |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setTokenSecret

▸ **setTokenSecret**(`secret`: string): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:152](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L152)*

#### Parameters:

Name | Type |
------ | ------ |
`secret` | string |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setTranslationFolders

▸ **setTranslationFolders**(`folders`: string[]): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:127](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L127)*

#### Parameters:

Name | Type |
------ | ------ |
`folders` | string[] |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setUFS

▸ **setUFS**(`ufs`: [UFS](../interfaces/_ufs_.ufs.md)): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:274](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L274)*

#### Parameters:

Name | Type |
------ | ------ |
`ufs` | [UFS](../interfaces/_ufs_.ufs.md) |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setUploadPath

▸ **setUploadPath**(`path`: string): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:162](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L162)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)

___

### setViewFolders

▸ **setViewFolders**(`folders`: string[]): [ConfigBuilder](_config_.configbuilder.md)

*Defined in [lynx/config.ts:122](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L122)*

#### Parameters:

Name | Type |
------ | ------ |
`folders` | string[] |

**Returns:** [ConfigBuilder](_config_.configbuilder.md)
