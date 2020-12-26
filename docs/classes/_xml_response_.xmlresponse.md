**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["xml.response"](../modules/_xml_response_.md) / XmlResponse

# Class: XmlResponse

## Hierarchy

* [RenderResponse](_render_response_.renderresponse.md)

  ↳ **XmlResponse**

## Index

### Constructors

* [constructor](_xml_response_.xmlresponse.md#constructor)

### Methods

* [performResponse](_xml_response_.xmlresponse.md#performresponse)

## Constructors

### constructor

\+ **new XmlResponse**(`view`: string, `context`: any): [XmlResponse](_xml_response_.xmlresponse.md)

*Inherited from [RenderResponse](_render_response_.renderresponse.md).[constructor](_render_response_.renderresponse.md#constructor)*

*Defined in [lynx/render.response.ts:9](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/render.response.ts#L9)*

The constructor

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`view` | string | the path to the view |
`context` | any | the context necessary to generate the template  |

**Returns:** [XmlResponse](_xml_response_.xmlresponse.md)

## Methods

### performResponse

▸ **performResponse**(`req`: ERequest, `res`: EResponse): void

*Overrides [RenderResponse](_render_response_.renderresponse.md).[performResponse](_render_response_.renderresponse.md#performresponse)*

*Defined in [lynx/xml.response.ts:5](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/xml.response.ts#L5)*

#### Parameters:

Name | Type |
------ | ------ |
`req` | ERequest |
`res` | EResponse |

**Returns:** void
