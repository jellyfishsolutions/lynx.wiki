**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["ufs"](../modules/_ufs_.md) / UFS

# Interface: UFS

## Hierarchy

* **UFS**

## Implemented by

* [LocalUFS](../classes/_ufs_.localufs.md)

## Index

### Methods

* [getToCache](_ufs_.ufs.md#gettocache)
* [stat](_ufs_.ufs.md#stat)
* [unlink](_ufs_.ufs.md#unlink)
* [uploadFile](_ufs_.ufs.md#uploadfile)
* [uploadFileFromCache](_ufs_.ufs.md#uploadfilefromcache)
* [uploadTempFile](_ufs_.ufs.md#uploadtempfile)

## Methods

### getToCache

▸ **getToCache**(`path`: string, `cachePath`: string): Promise<string\>

*Defined in [lynx/ufs.ts:9](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/ufs.ts#L9)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |
`cachePath` | string |

**Returns:** Promise<string\>

___

### stat

▸ **stat**(`path`: string): Promise<[Stat](_ufs_.stat.md)\>

*Defined in [lynx/ufs.ts:8](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/ufs.ts#L8)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |

**Returns:** Promise<[Stat](_ufs_.stat.md)\>

___

### unlink

▸ **unlink**(`path`: string, `cb`: (err: [Error](../classes/_status_error_.statuserror.md#error)) => void): void

*Defined in [lynx/ufs.ts:7](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/ufs.ts#L7)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |
`cb` | (err: [Error](../classes/_status_error_.statuserror.md#error)) => void |

**Returns:** void

___

### uploadFile

▸ **uploadFile**(`uploadMedia`: any): Promise<any\>

*Defined in [lynx/ufs.ts:10](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/ufs.ts#L10)*

#### Parameters:

Name | Type |
------ | ------ |
`uploadMedia` | any |

**Returns:** Promise<any\>

___

### uploadFileFromCache

▸ **uploadFileFromCache**(`path`: string, `cachePath`: string): Promise<void\>

*Defined in [lynx/ufs.ts:11](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/ufs.ts#L11)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |
`cachePath` | string |

**Returns:** Promise<void\>

___

### uploadTempFile

▸ **uploadTempFile**(`path`: string): Promise<{ fileName: string ; path: string  }\>

*Defined in [lynx/ufs.ts:12](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/ufs.ts#L12)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |

**Returns:** Promise<{ fileName: string ; path: string  }\>
