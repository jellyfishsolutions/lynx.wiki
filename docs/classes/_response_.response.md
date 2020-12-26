**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["response"](../modules/_response_.md) / Response

# Class: Response

This is the base class for any response returned by a non-API controller.
This class is used by the framework to correctly generate the response.

## Hierarchy

* **Response**

  ↳ [AsyncResponse](_async_response_.asyncresponse.md)

  ↳ [RenderResponse](_render_response_.renderresponse.md)

  ↳ [RedirectResponse](_redirect_response_.redirectresponse.md)

  ↳ [SkipResponse](_skip_response_.skipresponse.md)

  ↳ [UnauthorizedResponse](_unauthorized_response_.unauthorizedresponse.md)

## Index

### Methods

* [performResponse](_response_.response.md#performresponse)

## Methods

### performResponse

▸ `Abstract`**performResponse**(`req`: ERequest, `res`: EResponse): void

*Defined in [lynx/response.ts:13](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/response.ts#L13)*

Generate the correct response, injecting it to the standard Express response.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`req` | ERequest | the standard Express request |
`res` | EResponse | the standard Express response  |

**Returns:** void
