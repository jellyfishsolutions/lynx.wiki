**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["render.response"](../modules/_render_response_.md) / RenderResponse

# Class: RenderResponse

Generate an HTML response using the template engine.

## Hierarchy

* [Response](_response_.response.md)

  ↳ **RenderResponse**

  ↳↳ [XmlResponse](_xml_response_.xmlresponse.md)

## Index

### Constructors

* [constructor](_render_response_.renderresponse.md#constructor)

### Properties

* [context](_render_response_.renderresponse.md#context)
* [view](_render_response_.renderresponse.md#view)

### Methods

* [performResponse](_render_response_.renderresponse.md#performresponse)

## Constructors

### constructor

\+ **new RenderResponse**(`view`: string, `context`: any): [RenderResponse](_render_response_.renderresponse.md)

*Defined in [lynx/render.response.ts:9](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/render.response.ts#L9)*

The constructor

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`view` | string | the path to the view |
`context` | any | the context necessary to generate the template  |

**Returns:** [RenderResponse](_render_response_.renderresponse.md)

## Properties

### context

• `Private` **context**: any

*Defined in [lynx/render.response.ts:9](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/render.response.ts#L9)*

___

### view

• `Private` **view**: string

*Defined in [lynx/render.response.ts:8](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/render.response.ts#L8)*

## Methods

### performResponse

▸ **performResponse**(`req`: ERequest, `res`: EResponse): void

*Overrides [Response](_response_.response.md).[performResponse](_response_.response.md#performresponse)*

*Defined in [lynx/render.response.ts:22](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/render.response.ts#L22)*

#### Parameters:

Name | Type |
------ | ------ |
`req` | ERequest |
`res` | EResponse |

**Returns:** void
