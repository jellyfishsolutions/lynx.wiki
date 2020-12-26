**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["api-response-wrapper"](../modules/_api_response_wrapper_.md) / DefaultAPIResponseWrapper

# Class: DefaultAPIResponseWrapper

## Hierarchy

* **DefaultAPIResponseWrapper**

## Implements

* [APIResponseWrapper](../interfaces/_api_response_wrapper_.apiresponsewrapper.md)

## Index

### Methods

* [onError](_api_response_wrapper_.defaultapiresponsewrapper.md#onerror)
* [onSuccess](_api_response_wrapper_.defaultapiresponsewrapper.md#onsuccess)

## Methods

### onError

▸ **onError**(`error`: [Error](_status_error_.statuserror.md#error)): any

*Implementation of [APIResponseWrapper](../interfaces/_api_response_wrapper_.apiresponsewrapper.md)*

*Defined in [lynx/api-response-wrapper.ts:8](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/api-response-wrapper.ts#L8)*

#### Parameters:

Name | Type |
------ | ------ |
`error` | [Error](_status_error_.statuserror.md#error) |

**Returns:** any

___

### onSuccess

▸ **onSuccess**(`response`: any): any

*Implementation of [APIResponseWrapper](../interfaces/_api_response_wrapper_.apiresponsewrapper.md)*

*Defined in [lynx/api-response-wrapper.ts:15](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/api-response-wrapper.ts#L15)*

#### Parameters:

Name | Type |
------ | ------ |
`response` | any |

**Returns:** any
