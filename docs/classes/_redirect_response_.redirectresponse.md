**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["redirect.response"](../modules/_redirect_response_.md) / RedirectResponse

# Class: RedirectResponse

Generation of a redirect response.

## Hierarchy

* [Response](_response_.response.md)

  ↳ **RedirectResponse**

## Index

### Constructors

* [constructor](_redirect_response_.redirectresponse.md#constructor)

### Properties

* [path](_redirect_response_.redirectresponse.md#path)

### Methods

* [performResponse](_redirect_response_.redirectresponse.md#performresponse)

## Constructors

### constructor

\+ **new RedirectResponse**(`path`: string): [RedirectResponse](_redirect_response_.redirectresponse.md)

*Defined in [lynx/redirect.response.ts:8](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/redirect.response.ts#L8)*

Base constructor

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`path` | string | the redirect path  |

**Returns:** [RedirectResponse](_redirect_response_.redirectresponse.md)

## Properties

### path

• `Private` **path**: string

*Defined in [lynx/redirect.response.ts:8](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/redirect.response.ts#L8)*

## Methods

### performResponse

▸ **performResponse**(`_`: ERequest, `res`: EResponse): void

*Overrides [Response](_response_.response.md).[performResponse](_response_.response.md#performresponse)*

*Defined in [lynx/redirect.response.ts:19](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/redirect.response.ts#L19)*

#### Parameters:

Name | Type |
------ | ------ |
`_` | ERequest |
`res` | EResponse |

**Returns:** void
