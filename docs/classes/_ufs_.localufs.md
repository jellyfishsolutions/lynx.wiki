**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["ufs"](../modules/_ufs_.md) / LocalUFS

# Class: LocalUFS

## Hierarchy

* **LocalUFS**

## Implements

* [UFS](../interfaces/_ufs_.ufs.md)

## Index

### Methods

* [getToCache](_ufs_.localufs.md#gettocache)
* [stat](_ufs_.localufs.md#stat)
* [unlink](_ufs_.localufs.md#unlink)
* [uploadFile](_ufs_.localufs.md#uploadfile)
* [uploadFileFromCache](_ufs_.localufs.md#uploadfilefromcache)
* [uploadTempFile](_ufs_.localufs.md#uploadtempfile)

## Methods

### getToCache

▸ **getToCache**(`path`: string, `_`: string): Promise<string\>

*Implementation of [UFS](../interfaces/_ufs_.ufs.md)*

*Defined in [lynx/ufs.ts:35](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/ufs.ts#L35)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |
`_` | string |

**Returns:** Promise<string\>

___

### stat

▸ **stat**(`path`: string): Promise<[Stat](../interfaces/_ufs_.stat.md)\>

*Implementation of [UFS](../interfaces/_ufs_.ufs.md)*

*Defined in [lynx/ufs.ts:24](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/ufs.ts#L24)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |

**Returns:** Promise<[Stat](../interfaces/_ufs_.stat.md)\>

___

### unlink

▸ **unlink**(`path`: string, `cb`: (err: [Error](_status_error_.statuserror.md#error)) => void): void

*Defined in [lynx/ufs.ts:20](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/ufs.ts#L20)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |
`cb` | (err: [Error](_status_error_.statuserror.md#error)) => void |

**Returns:** void

___

### uploadFile

▸ **uploadFile**(`uploadMedia`: any): Promise<any\>

*Implementation of [UFS](../interfaces/_ufs_.ufs.md)*

*Defined in [lynx/ufs.ts:41](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/ufs.ts#L41)*

#### Parameters:

Name | Type |
------ | ------ |
`uploadMedia` | any |

**Returns:** Promise<any\>

___

### uploadFileFromCache

▸ **uploadFileFromCache**(`path`: string, `cachePath`: string): Promise<void\>

*Implementation of [UFS](../interfaces/_ufs_.ufs.md)*

*Defined in [lynx/ufs.ts:47](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/ufs.ts#L47)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |
`cachePath` | string |

**Returns:** Promise<void\>

___

### uploadTempFile

▸ **uploadTempFile**(`path`: string): Promise<{ fileName: string ; path: string  }\>

*Implementation of [UFS](../interfaces/_ufs_.ufs.md)*

*Defined in [lynx/ufs.ts:62](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/ufs.ts#L62)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |

**Returns:** Promise<{ fileName: string ; path: string  }\>
