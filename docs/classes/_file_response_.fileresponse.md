**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["file.response"](../modules/_file_response_.md) / FileResponse

# Class: FileResponse

Generation of a File response.

## Hierarchy

* [AsyncResponse](_async_response_.asyncresponse.md)

  ↳ **FileResponse**

## Index

### Constructors

* [constructor](_file_response_.fileresponse.md#constructor)

### Properties

* [\_contentType](_file_response_.fileresponse.md#_contenttype)
* [\_fileName](_file_response_.fileresponse.md#_filename)
* [\_options](_file_response_.fileresponse.md#_options)
* [path](_file_response_.fileresponse.md#path)

### Accessors

* [contentType](_file_response_.fileresponse.md#contenttype)
* [fileName](_file_response_.fileresponse.md#filename)
* [options](_file_response_.fileresponse.md#options)

### Methods

* [asyncResponse](_file_response_.fileresponse.md#asyncresponse)
* [download](_file_response_.fileresponse.md#download)
* [performResponse](_file_response_.fileresponse.md#performresponse)

## Constructors

### constructor

\+ **new FileResponse**(`path`: string): [FileResponse](_file_response_.fileresponse.md)

*Defined in [lynx/file.response.ts:36](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/file.response.ts#L36)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |

**Returns:** [FileResponse](_file_response_.fileresponse.md)

## Properties

### \_contentType

• `Private` `Optional` **\_contentType**: undefined \| string

*Defined in [lynx/file.response.ts:34](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/file.response.ts#L34)*

___

### \_fileName

• `Private` **\_fileName**: string

*Defined in [lynx/file.response.ts:35](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/file.response.ts#L35)*

___

### \_options

• `Private` `Optional` **\_options**: [FileOptions](../interfaces/_file_response_.fileoptions.md)

*Defined in [lynx/file.response.ts:36](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/file.response.ts#L36)*

___

### path

• `Private` `Readonly` **path**: string

*Defined in [lynx/file.response.ts:33](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/file.response.ts#L33)*

## Accessors

### contentType

• set **contentType**(`value`: string): void

*Defined in [lynx/file.response.ts:46](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/file.response.ts#L46)*

Set the content type of the response.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`value` | string | the content type  |

**Returns:** void

___

### fileName

• set **fileName**(`value`: string): void

*Defined in [lynx/file.response.ts:54](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/file.response.ts#L54)*

Set the name of the file to download

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`value` | string | the name of the file  |

**Returns:** void

___

### options

• set **options**(`value`: [FileOptions](../interfaces/_file_response_.fileoptions.md)): void

*Defined in [lynx/file.response.ts:62](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/file.response.ts#L62)*

Set the file options, to correctly generate the response.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`value` | [FileOptions](../interfaces/_file_response_.fileoptions.md) | the FileOptions  |

**Returns:** void

## Methods

### asyncResponse

▸ **asyncResponse**(`_`: ERequest, `res`: EResponse): Promise<void\>

*Overrides [AsyncResponse](_async_response_.asyncresponse.md).[asyncResponse](_async_response_.asyncresponse.md#asyncresponse)*

*Defined in [lynx/file.response.ts:77](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/file.response.ts#L77)*

Generation of the response.
This method can eventually perform some transformation on output if a
FileOptions was specified.

#### Parameters:

Name | Type |
------ | ------ |
`_` | ERequest |
`res` | EResponse |

**Returns:** Promise<void\>

___

### download

▸ `Private`**download**(`res`: EResponse, `path`: string): void

*Defined in [lynx/file.response.ts:66](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/file.response.ts#L66)*

#### Parameters:

Name | Type |
------ | ------ |
`res` | EResponse |
`path` | string |

**Returns:** void

___

### performResponse

▸ **performResponse**(`req`: ERequest, `res`: EResponse): void

*Inherited from [AsyncResponse](_async_response_.asyncresponse.md).[performResponse](_async_response_.asyncresponse.md#performresponse)*

*Overrides [Response](_response_.response.md).[performResponse](_response_.response.md#performresponse)*

*Defined in [lynx/async.response.ts:17](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/async.response.ts#L17)*

#### Parameters:

Name | Type |
------ | ------ |
`req` | ERequest |
`res` | EResponse |

**Returns:** void
