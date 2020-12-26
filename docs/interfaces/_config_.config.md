**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["config"](../modules/_config_.md) / Config

# Interface: Config

## Hierarchy

* **Config**

## Index

### Properties

* [cachePath](_config_.config.md#cachepath)
* [cachingImages](_config_.config.md#cachingimages)
* [controllersFolders](_config_.config.md#controllersfolders)
* [db](_config_.config.md#db)
* [defaultLanguage](_config_.config.md#defaultlanguage)
* [disableMigrations](_config_.config.md#disablemigrations)
* [disabledDb](_config_.config.md#disableddb)
* [disabledGraphQL](_config_.config.md#disabledgraphql)
* [jsonLimit](_config_.config.md#jsonlimit)
* [mailFactoryConstructor](_config_.config.md#mailfactoryconstructor)
* [mailer](_config_.config.md#mailer)
* [middlewaresFolders](_config_.config.md#middlewaresfolders)
* [migrationsFolders](_config_.config.md#migrationsfolders)
* [onDatabaseInit](_config_.config.md#ondatabaseinit)
* [onlyModules](_config_.config.md#onlymodules)
* [publicFolders](_config_.config.md#publicfolders)
* [sessionSecret](_config_.config.md#sessionsecret)
* [sessionStore](_config_.config.md#sessionstore)
* [templatingFolders](_config_.config.md#templatingfolders)
* [tokenSecret](_config_.config.md#tokensecret)
* [translationFolders](_config_.config.md#translationfolders)
* [ufs](_config_.config.md#ufs)
* [uploadPath](_config_.config.md#uploadpath)
* [viewFolders](_config_.config.md#viewfolders)

## Properties

### cachePath

•  **cachePath**: string

*Defined in [lynx/config.ts:44](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L44)*

___

### cachingImages

•  **cachingImages**: boolean

*Defined in [lynx/config.ts:48](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L48)*

___

### controllersFolders

•  **controllersFolders**: string[]

*Defined in [lynx/config.ts:24](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L24)*

___

### db

•  **db**: { database: string ; entities: string[] ; host: string ; logging: boolean ; password: string ; port: number ; synchronize: boolean ; type: string ; username: string  }

*Defined in [lynx/config.ts:8](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L8)*

#### Type declaration:

Name | Type |
------ | ------ |
`database` | string |
`entities` | string[] |
`host` | string |
`logging` | boolean |
`password` | string |
`port` | number |
`synchronize` | boolean |
`type` | string |
`username` | string |

___

### defaultLanguage

•  **defaultLanguage**: string

*Defined in [lynx/config.ts:42](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L42)*

___

### disableMigrations

•  **disableMigrations**: boolean

*Defined in [lynx/config.ts:27](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L27)*

___

### disabledDb

•  **disabledDb**: boolean

*Defined in [lynx/config.ts:7](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L7)*

___

### disabledGraphQL

•  **disabledGraphQL**: boolean

*Defined in [lynx/config.ts:19](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L19)*

___

### jsonLimit

• `Optional` **jsonLimit**: undefined \| string

*Defined in [lynx/config.ts:45](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L45)*

___

### mailFactoryConstructor

•  **mailFactoryConstructor**: () => [MailClient](_mail_client_.mailclient.md)

*Defined in [lynx/config.ts:41](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L41)*

___

### mailer

•  **mailer**: { auth: { pass: string ; user: string  } ; host: string ; port: number ; secure: boolean ; sender: string  }

*Defined in [lynx/config.ts:31](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L31)*

#### Type declaration:

Name | Type |
------ | ------ |
`auth` | { pass: string ; user: string  } |
`host` | string |
`port` | number |
`secure` | boolean |
`sender` | string |

___

### middlewaresFolders

•  **middlewaresFolders**: string[]

*Defined in [lynx/config.ts:23](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L23)*

___

### migrationsFolders

•  **migrationsFolders**: string[]

*Defined in [lynx/config.ts:25](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L25)*

___

### onDatabaseInit

•  **onDatabaseInit**: () => void

*Defined in [lynx/config.ts:47](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L47)*

___

### onlyModules

•  **onlyModules**: boolean

*Defined in [lynx/config.ts:49](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L49)*

___

### publicFolders

•  **publicFolders**: string[]

*Defined in [lynx/config.ts:20](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L20)*

___

### sessionSecret

•  **sessionSecret**: string

*Defined in [lynx/config.ts:28](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L28)*

___

### sessionStore

• `Optional` **sessionStore**: any

*Defined in [lynx/config.ts:29](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L29)*

___

### templatingFolders

•  **templatingFolders**: string[]

*Defined in [lynx/config.ts:26](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L26)*

___

### tokenSecret

•  **tokenSecret**: string

*Defined in [lynx/config.ts:30](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L30)*

___

### translationFolders

•  **translationFolders**: string[]

*Defined in [lynx/config.ts:22](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L22)*

___

### ufs

•  **ufs**: [UFS](_ufs_.ufs.md)

*Defined in [lynx/config.ts:46](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L46)*

___

### uploadPath

•  **uploadPath**: string

*Defined in [lynx/config.ts:43](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L43)*

___

### viewFolders

•  **viewFolders**: string[]

*Defined in [lynx/config.ts:21](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/config.ts#L21)*
