**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["base.controller"](../modules/_base_controller_.md) / BaseController

# Class: BaseController

This class defines the basic class for any controllers. It implements a lot
of utility methods in order to correctly generate any response.

## Hierarchy

* **BaseController**

  ↳ [ErrorController](_error_controller_.errorcontroller.md)

## Index

### Constructors

* [constructor](_base_controller_.basecontroller.md#constructor)

### Properties

* [\_metadata](_base_controller_.basecontroller.md#_metadata)
* [app](_base_controller_.basecontroller.md#app)
* [logger](_base_controller_.basecontroller.md#logger)

### Accessors

* [metadata](_base_controller_.basecontroller.md#metadata)

### Methods

* [addErrorMessage](_base_controller_.basecontroller.md#adderrormessage)
* [addFlashMessage](_base_controller_.basecontroller.md#addflashmessage)
* [addSuccessMessage](_base_controller_.basecontroller.md#addsuccessmessage)
* [addToContext](_base_controller_.basecontroller.md#addtocontext)
* [download](_base_controller_.basecontroller.md#download)
* [error](_base_controller_.basecontroller.md#error)
* [format](_base_controller_.basecontroller.md#format)
* [next](_base_controller_.basecontroller.md#next)
* [postConstructor](_base_controller_.basecontroller.md#postconstructor)
* [redirect](_base_controller_.basecontroller.md#redirect)
* [render](_base_controller_.basecontroller.md#render)
* [route](_base_controller_.basecontroller.md#route)
* [sendMail](_base_controller_.basecontroller.md#sendmail)
* [sendRawMail](_base_controller_.basecontroller.md#sendrawmail)
* [tr](_base_controller_.basecontroller.md#tr)
* [trFormat](_base_controller_.basecontroller.md#trformat)
* [unauthorized](_base_controller_.basecontroller.md#unauthorized)
* [xml](_base_controller_.basecontroller.md#xml)

## Constructors

### constructor

\+ **new BaseController**(`app`: [App](_app_.app.md)): [BaseController](_base_controller_.basecontroller.md)

*Defined in [lynx/base.controller.ts:66](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L66)*

#### Parameters:

Name | Type |
------ | ------ |
`app` | [App](_app_.app.md) |

**Returns:** [BaseController](_base_controller_.basecontroller.md)

## Properties

### \_metadata

• `Private` **\_metadata**: [LynxControllerMetadata](../interfaces/_decorators_.lynxcontrollermetadata.md)

*Defined in [lynx/base.controller.ts:61](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L61)*

___

### app

•  **app**: [App](_app_.app.md)

*Defined in [lynx/base.controller.ts:60](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L60)*

___

### logger

•  **logger**: [Logger](_logger_.logger.md) = logger

*Defined in [lynx/base.controller.ts:62](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L62)*

## Accessors

### metadata

• get **metadata**(): [LynxControllerMetadata](../interfaces/_decorators_.lynxcontrollermetadata.md)

*Defined in [lynx/base.controller.ts:64](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L64)*

**Returns:** [LynxControllerMetadata](../interfaces/_decorators_.lynxcontrollermetadata.md)

## Methods

### addErrorMessage

▸ **addErrorMessage**(`msg`: string, `req`: [Request](../interfaces/_request_.request.md)): void

*Defined in [lynx/base.controller.ts:181](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L181)*

Add an error flash message in the current request.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`msg` | string | the string (can be localized) of the message |
`req` | [Request](../interfaces/_request_.request.md) | the request  |

**Returns:** void

___

### addFlashMessage

▸ **addFlashMessage**(`msg`: [FlashMessage](../interfaces/_base_controller_.flashmessage.md), `req`: [Request](../interfaces/_request_.request.md)): void

*Defined in [lynx/base.controller.ts:156](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L156)*

Add a flash message in the current request.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`msg` | [FlashMessage](../interfaces/_base_controller_.flashmessage.md) | the FlashMessage to be included |
`req` | [Request](../interfaces/_request_.request.md) | the request  |

**Returns:** void

___

### addSuccessMessage

▸ **addSuccessMessage**(`msg`: string, `req`: [Request](../interfaces/_request_.request.md)): void

*Defined in [lynx/base.controller.ts:172](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L172)*

Add a success flash message in the current request.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`msg` | string | the string (can be localized) of the message |
`req` | [Request](../interfaces/_request_.request.md) | the request  |

**Returns:** void

___

### addToContext

▸ **addToContext**(`req`: [Request](../interfaces/_request_.request.md), `key`: string, `value`: any): void

*Defined in [lynx/base.controller.ts:86](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L86)*

Add a value to the current request context.
Any variable added with this method will available in the template context
thought the @method render method.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`req` | [Request](../interfaces/_request_.request.md) | the current Request |
`key` | string | the key of the value to add |
`value` | any | the value to add  |

**Returns:** void

___

### download

▸ **download**(`path`: string \| [Media](_entities_media_entity_.media.md), `options?`: [FileOptions](../interfaces/_file_response_.fileoptions.md)): [FileResponse](_file_response_.fileresponse.md)

*Defined in [lynx/base.controller.ts:191](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L191)*

Generate a response suitable to file download. This method can also be
used to generate images of specific dimensions.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`path` | string \| [Media](_entities_media_entity_.media.md) | the string path of the file, or a Media object to be downloaded |
`options?` | [FileOptions](../interfaces/_file_response_.fileoptions.md) | options to correctly generate the output file  |

**Returns:** [FileResponse](_file_response_.fileresponse.md)

___

### error

▸ **error**(`status`: number, `message`: string): [StatusError](_status_error_.statuserror.md)

*Defined in [lynx/base.controller.ts:102](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L102)*

Utility method to generate an error with a status code.
This method should be used instead of the usual throw new Error(msg).
In this way, a proper HTTP status code can be used (for example, 404 or 500),
instead of the default 400.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`status` | number | the http status code to return |
`message` | string | the error message |

**Returns:** [StatusError](_status_error_.statuserror.md)

a new @type StatusError object

___

### format

▸ `Private`**format**(`fmt`: string, ...`args`: any): string

*Defined in [lynx/base.controller.ts:319](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L319)*

#### Parameters:

Name | Type |
------ | ------ |
`fmt` | string |
`...args` | any |

**Returns:** string

___

### next

▸ **next**(): [SkipResponse](_skip_response_.skipresponse.md)

*Defined in [lynx/base.controller.ts:222](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L222)*

Generate a skip resopnse. In this particuar case, the original Express `next()`
will be executed, causing the controller chain to continue its execution.

**Returns:** [SkipResponse](_skip_response_.skipresponse.md)

___

### postConstructor

▸ **postConstructor**(): Promise<void\>

*Defined in [lynx/base.controller.ts:76](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L76)*

This method is called only when the constructed has been completed.
Since this method is async, it can be used to perform some initialization
that needed the use of the await keyword.

**Returns:** Promise<void\>

___

### redirect

▸ **redirect**(`routeName`: string, `routeParams?`: any): [RedirectResponse](_redirect_response_.redirectresponse.md)

*Defined in [lynx/base.controller.ts:147](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L147)*

Redirect the current route to another

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`routeName` | string | the new of the target route |
`routeParams?` | any | a plain object containing the paramters for the route.  |

**Returns:** [RedirectResponse](_redirect_response_.redirectresponse.md)

___

### render

▸ **render**(`view`: string, `req`: [Request](../interfaces/_request_.request.md), `context?`: any): [RenderResponse](_render_response_.renderresponse.md)

*Defined in [lynx/base.controller.ts:126](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L126)*

Generate a web page starting from a template and using a generated context.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`view` | string | the name of the view |
`req` | [Request](../interfaces/_request_.request.md) | the request object |
`context?` | any | a plain object containing any necessary data needed by the view  |

**Returns:** [RenderResponse](_render_response_.renderresponse.md)

___

### route

▸ **route**(`name`: string, `parameters?`: any): string

*Defined in [lynx/base.controller.ts:116](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L116)*

This method generate an url to a route starting from the route name and
optionally its parameters.
If a parameter not is used to generate the route url, it will be appended
as a query parameter.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`name` | string | the name of the route |
`parameters?` | any | a plain object containing the paramters for the route.  |

**Returns:** string

___

### sendMail

▸ **sendMail**(`req`: express.Request, `dest`: string \| string[], `subjectTemplateString`: string, `textTemplate`: string, `htmlTemplate`: string, `context`: any): Promise<boolean\>

*Defined in [lynx/base.controller.ts:280](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L280)*

Utility method to send an email from a controller. This method is async,
so use the await keyword (or eventually a promise) to correctly read the
return value.
This method uses the template engine to compile the email.
NOTE: internally, this method uses the `sendRawMail` method.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`req` | express.Request | the current request |
`dest` | string \| string[] | the email destination (can also be an array of addresses) |
`subjectTemplateString` | string | the subject of the email, that can also be a string template |
`textTemplate` | string | the text version of the email, referencing a path in the view folders |
`htmlTemplate` | string | the html version of the email, referencing a path in the view folders |
`context` | any | a plain object containing any necessary data needed by the view  |

**Returns:** Promise<boolean\>

___

### sendRawMail

▸ **sendRawMail**(`dest`: string \| string[], `subject`: string, `text`: string, `html`: string): Promise<boolean\>

*Defined in [lynx/base.controller.ts:258](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L258)*

Utility method to send emails from a controller.
This method is similar to the `sendMail` method, but define a lower level API.
Indeed, it directly accepts the text and the html of the email, and not the templates urls.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`dest` | string \| string[] | the email destination (can also be an array of addresses) |
`subject` | string | the subject of the email |
`text` | string | the text version of the email |
`html` | string | the html version of the email  |

**Returns:** Promise<boolean\>

___

### tr

▸ **tr**(`str`: string, `req`: [Request](../interfaces/_request_.request.md)): string

*Defined in [lynx/base.controller.ts:303](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L303)*

Utility method to obtain a translated string.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`str` | string | the string key to be translated |
`req` | [Request](../interfaces/_request_.request.md) | the original request  |

**Returns:** string

___

### trFormat

▸ **trFormat**(`str`: string, `req`: [Request](../interfaces/_request_.request.md), ...`args`: any): string

*Defined in [lynx/base.controller.ts:314](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L314)*

Utility method to obtain a translated string, formatted with parameters.
Each parameter should be encoded as {0}, {1}, etc...

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`str` | string | the string key to be translated |
`req` | [Request](../interfaces/_request_.request.md) | the original request |
`...args` | any | the arguments to format the string  |

**Returns:** string

___

### unauthorized

▸ **unauthorized**(): [UnauthorizedResponse](_unauthorized_response_.unauthorizedresponse.md)

*Defined in [lynx/base.controller.ts:214](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L214)*

Generate an unauthorized response.

**Returns:** [UnauthorizedResponse](_unauthorized_response_.unauthorizedresponse.md)

___

### xml

▸ **xml**(`view`: string, `req`: [Request](../interfaces/_request_.request.md), `context?`: any): [XmlResponse](_xml_response_.xmlresponse.md)

*Defined in [lynx/base.controller.ts:235](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.controller.ts#L235)*

Generate a response as an Xml file, but starting from a standard Nunjuks template.
This response is very similar to the standard render response. The main difference is the
the `contentType`, setted do `application/xml`.
Moreover, the flash messages are ignored.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`view` | string | the name of the view |
`req` | [Request](../interfaces/_request_.request.md) | the request object |
`context?` | any | a plain object containing any necessary data needed by the view  |

**Returns:** [XmlResponse](_xml_response_.xmlresponse.md)
