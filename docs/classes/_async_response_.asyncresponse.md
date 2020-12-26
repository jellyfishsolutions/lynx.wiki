**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["async.response"](../modules/_async_response_.md) / AsyncResponse

# Class: AsyncResponse

This class simply wrap the original Response class in order to add async/await
functionality, improving code readability and maintenability.

## Hierarchy

* [Response](_response_.response.md)

  ↳ **AsyncResponse**

  ↳↳ [FileResponse](_file_response_.fileresponse.md)

## Index

### Methods

* [asyncResponse](_async_response_.asyncresponse.md#asyncresponse)
* [performResponse](_async_response_.asyncresponse.md#performresponse)

## Methods

### asyncResponse

▸ `Abstract`**asyncResponse**(`req`: ERequest, `res`: EResponse): Promise<void\>

*Defined in [lynx/async.response.ts:15](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/async.response.ts#L15)*

Generate the correct response, injecting it to the standard Express response.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`req` | ERequest | the standard Express request |
`res` | EResponse | the standard Express response  |

**Returns:** Promise<void\>

___

### performResponse

▸ **performResponse**(`req`: ERequest, `res`: EResponse): void

*Overrides [Response](_response_.response.md).[performResponse](_response_.response.md#performresponse)*

*Defined in [lynx/async.response.ts:17](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/async.response.ts#L17)*

#### Parameters:

Name | Type |
------ | ------ |
`req` | ERequest |
`res` | EResponse |

**Returns:** void
