**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["request"](../modules/_request_.md) / Request

# Interface: Request<P, ResBody, ReqBody\>

The standard Lynx request, uses in any request.
It extends the stnadard Express request, with the user property and with
the files arrays from the Multer library.

## Type parameters

Name | Type | Default |
------ | ------ | ------ |
`P` | core.Params | ParamsDictionary |
`ResBody` | - | any |
`ReqBody` | - | any |

## Hierarchy

* Request

  ↳ **Request**

## Implements

* ReadableStream

## Index

### Constructors

* [constructor](_request_.request.md#constructor)

### Properties

* [accepted](_request_.request.md#accepted)
* [app](_request_.request.md#app)
* [baseUrl](_request_.request.md#baseurl)
* [body](_request_.request.md#body)
* [complete](_request_.request.md#complete)
* [connection](_request_.request.md#connection)
* [cookies](_request_.request.md#cookies)
* [destroyed](_request_.request.md#destroyed)
* [files](_request_.request.md#files)
* [fresh](_request_.request.md#fresh)
* [headers](_request_.request.md#headers)
* [host](_request_.request.md#host)
* [hostname](_request_.request.md#hostname)
* [httpVersion](_request_.request.md#httpversion)
* [httpVersionMajor](_request_.request.md#httpversionmajor)
* [httpVersionMinor](_request_.request.md#httpversionminor)
* [ip](_request_.request.md#ip)
* [ips](_request_.request.md#ips)
* [lynx](_request_.request.md#lynx)
* [lynxContext](_request_.request.md#lynxcontext)
* [method](_request_.request.md#method)
* [next](_request_.request.md#next)
* [originalUrl](_request_.request.md#originalurl)
* [params](_request_.request.md#params)
* [path](_request_.request.md#path)
* [protocol](_request_.request.md#protocol)
* [query](_request_.request.md#query)
* [rawHeaders](_request_.request.md#rawheaders)
* [rawTrailers](_request_.request.md#rawtrailers)
* [readable](_request_.request.md#readable)
* [readableHighWaterMark](_request_.request.md#readablehighwatermark)
* [readableLength](_request_.request.md#readablelength)
* [readableObjectMode](_request_.request.md#readableobjectmode)
* [res](_request_.request.md#res)
* [route](_request_.request.md#route)
* [secure](_request_.request.md#secure)
* [signedCookies](_request_.request.md#signedcookies)
* [socket](_request_.request.md#socket)
* [stale](_request_.request.md#stale)
* [statusCode](_request_.request.md#statuscode)
* [statusMessage](_request_.request.md#statusmessage)
* [subdomains](_request_.request.md#subdomains)
* [trailers](_request_.request.md#trailers)
* [url](_request_.request.md#url)
* [user](_request_.request.md#user)
* [xhr](_request_.request.md#xhr)

### Methods

* [[Symbol.asyncIterator]](_request_.request.md#[symbol.asynciterator])
* [\_destroy](_request_.request.md#_destroy)
* [\_read](_request_.request.md#_read)
* [accepts](_request_.request.md#accepts)
* [acceptsCharsets](_request_.request.md#acceptscharsets)
* [acceptsEncodings](_request_.request.md#acceptsencodings)
* [acceptsLanguages](_request_.request.md#acceptslanguages)
* [addListener](_request_.request.md#addlistener)
* [destroy](_request_.request.md#destroy)
* [emit](_request_.request.md#emit)
* [eventNames](_request_.request.md#eventnames)
* [get](_request_.request.md#get)
* [getMaxListeners](_request_.request.md#getmaxlisteners)
* [header](_request_.request.md#header)
* [is](_request_.request.md#is)
* [isPaused](_request_.request.md#ispaused)
* [listenerCount](_request_.request.md#listenercount)
* [listeners](_request_.request.md#listeners)
* [off](_request_.request.md#off)
* [on](_request_.request.md#on)
* [once](_request_.request.md#once)
* [param](_request_.request.md#param)
* [pause](_request_.request.md#pause)
* [pipe](_request_.request.md#pipe)
* [prependListener](_request_.request.md#prependlistener)
* [prependOnceListener](_request_.request.md#prependoncelistener)
* [push](_request_.request.md#push)
* [range](_request_.request.md#range)
* [rawListeners](_request_.request.md#rawlisteners)
* [read](_request_.request.md#read)
* [removeAllListeners](_request_.request.md#removealllisteners)
* [removeListener](_request_.request.md#removelistener)
* [resume](_request_.request.md#resume)
* [setEncoding](_request_.request.md#setencoding)
* [setMaxListeners](_request_.request.md#setmaxlisteners)
* [setTimeout](_request_.request.md#settimeout)
* [unpipe](_request_.request.md#unpipe)
* [unshift](_request_.request.md#unshift)
* [wrap](_request_.request.md#wrap)
* [from](_request_.request.md#from)

## Constructors

### constructor

\+ **new Request**(`socket`: Socket): [Request](_request_.request.md)

*Inherited from [Request](_request_.request.md).[constructor](_request_.request.md#constructor)*

*Overrides void*

*Defined in node_modules/@types/node/http.d.ts:290*

#### Parameters:

Name | Type |
------ | ------ |
`socket` | Socket |

**Returns:** [Request](_request_.request.md)

## Properties

### accepted

•  **accepted**: MediaType[]

*Inherited from [Request](_request_.request.md).[accepted](_request_.request.md#accepted)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:334*

Return an array of Accepted media types
ordered from highest quality to lowest.

___

### app

•  **app**: Application

*Inherited from [Request](_request_.request.md).[app](_request_.request.md#app)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:477*

___

### baseUrl

•  **baseUrl**: string

*Inherited from [Request](_request_.request.md).[baseUrl](_request_.request.md#baseurl)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:475*

___

### body

•  **body**: ReqBody

*Inherited from [Request](_request_.request.md).[body](_request_.request.md#body)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:456*

___

### complete

•  **complete**: boolean

*Inherited from [Request](_request_.request.md).[complete](_request_.request.md#complete)*

*Defined in node_modules/@types/node/http.d.ts:296*

___

### connection

•  **connection**: Socket

*Inherited from [Request](_request_.request.md).[connection](_request_.request.md#connection)*

*Defined in node_modules/@types/node/http.d.ts:300*

**`deprecate`** Use `socket` instead.

___

### cookies

•  **cookies**: any

*Inherited from [Request](_request_.request.md).[cookies](_request_.request.md#cookies)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:459*

___

### destroyed

•  **destroyed**: boolean

*Inherited from [Request](_request_.request.md).[destroyed](_request_.request.md#destroyed)*

*Defined in node_modules/@types/node/stream.d.ts:32*

___

### files

•  **files**: File[]

*Defined in [lynx/request.ts:12](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/request.ts#L12)*

___

### fresh

•  **fresh**: boolean

*Inherited from [Request](_request_.request.md).[fresh](_request_.request.md#fresh)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:441*

Check if the request is fresh, aka
Last-Modified and/or the ETag
still match.

___

### headers

•  **headers**: IncomingHttpHeaders

*Inherited from [Request](_request_.request.md).[headers](_request_.request.md#headers)*

*Defined in node_modules/@types/node/http.d.ts:302*

___

### host

•  **host**: string

*Inherited from [Request](_request_.request.md).[host](_request_.request.md#host)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:434*

**`deprecated`** Use hostname instead.

___

### hostname

•  **hostname**: string

*Inherited from [Request](_request_.request.md).[hostname](_request_.request.md#hostname)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:429*

Parse the "Host" header field hostname.

___

### httpVersion

•  **httpVersion**: string

*Inherited from [Request](_request_.request.md).[httpVersion](_request_.request.md#httpversion)*

*Defined in node_modules/@types/node/http.d.ts:293*

___

### httpVersionMajor

•  **httpVersionMajor**: number

*Inherited from [Request](_request_.request.md).[httpVersionMajor](_request_.request.md#httpversionmajor)*

*Defined in node_modules/@types/node/http.d.ts:294*

___

### httpVersionMinor

•  **httpVersionMinor**: number

*Inherited from [Request](_request_.request.md).[httpVersionMinor](_request_.request.md#httpversionminor)*

*Defined in node_modules/@types/node/http.d.ts:295*

___

### ip

•  **ip**: string

*Inherited from [Request](_request_.request.md).[ip](_request_.request.md#ip)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:396*

Return the remote address, or when
"trust proxy" is `true` return
the upstream addr.

___

### ips

•  **ips**: string[]

*Inherited from [Request](_request_.request.md).[ips](_request_.request.md#ips)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:406*

When "trust proxy" is `true`, parse
the "X-Forwarded-For" ip address list.

For example if the value were "client, proxy1, proxy2"
you would receive the array `["client", "proxy1", "proxy2"]`
where "proxy2" is the furthest down-stream.

___

### lynx

•  **lynx**: { route: [LynxRouteMetadata](_decorators_.lynxroutemetadata.md)  }

*Defined in [lynx/request.ts:13](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/request.ts#L13)*

#### Type declaration:

Name | Type |
------ | ------ |
`route` | [LynxRouteMetadata](_decorators_.lynxroutemetadata.md) |

___

### lynxContext

•  **lynxContext**: any

*Defined in [lynx/request.ts:10](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/request.ts#L10)*

___

### method

•  **method**: string

*Inherited from [Request](_request_.request.md).[method](_request_.request.md#method)*

*Overrides void*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:461*

___

### next

• `Optional` **next**: NextFunction

*Inherited from [Request](_request_.request.md).[next](_request_.request.md#next)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:484*

___

### originalUrl

•  **originalUrl**: string

*Inherited from [Request](_request_.request.md).[originalUrl](_request_.request.md#originalurl)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:471*

___

### params

•  **params**: P

*Inherited from [Request](_request_.request.md).[params](_request_.request.md#params)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:463*

___

### path

•  **path**: string

*Inherited from [Request](_request_.request.md).[path](_request_.request.md#path)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:424*

Short-hand for `url.parse(req.url).pathname`.

___

### protocol

•  **protocol**: string

*Inherited from [Request](_request_.request.md).[protocol](_request_.request.md#protocol)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:382*

Return the protocol string "http" or "https"
when requested with TLS. When the "trust proxy"
setting is enabled the "X-Forwarded-Proto" header
field will be trusted. If you're running behind
a reverse proxy that supplies https for you this
may be enabled.

___

### query

•  **query**: any

*Inherited from [Request](_request_.request.md).[query](_request_.request.md#query)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:465*

___

### rawHeaders

•  **rawHeaders**: string[]

*Inherited from [Request](_request_.request.md).[rawHeaders](_request_.request.md#rawheaders)*

*Defined in node_modules/@types/node/http.d.ts:303*

___

### rawTrailers

•  **rawTrailers**: string[]

*Inherited from [Request](_request_.request.md).[rawTrailers](_request_.request.md#rawtrailers)*

*Defined in node_modules/@types/node/http.d.ts:305*

___

### readable

•  **readable**: boolean

*Inherited from [Request](_request_.request.md).[readable](_request_.request.md#readable)*

*Defined in node_modules/@types/node/stream.d.ts:28*

___

### readableHighWaterMark

• `Readonly` **readableHighWaterMark**: number

*Inherited from [Request](_request_.request.md).[readableHighWaterMark](_request_.request.md#readablehighwatermark)*

*Defined in node_modules/@types/node/stream.d.ts:29*

___

### readableLength

• `Readonly` **readableLength**: number

*Inherited from [Request](_request_.request.md).[readableLength](_request_.request.md#readablelength)*

*Defined in node_modules/@types/node/stream.d.ts:30*

___

### readableObjectMode

• `Readonly` **readableObjectMode**: boolean

*Inherited from [Request](_request_.request.md).[readableObjectMode](_request_.request.md#readableobjectmode)*

*Defined in node_modules/@types/node/stream.d.ts:31*

___

### res

• `Optional` **res**: [Response](../classes/_response_.response.md)<ResBody\>

*Inherited from [Request](_request_.request.md).[res](_request_.request.md#res)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:483*

After middleware.init executed, Request will contain res and next properties
See: express/lib/middleware/init.js

___

### route

•  **route**: any

*Inherited from [Request](_request_.request.md).[route](_request_.request.md#route)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:467*

___

### secure

•  **secure**: boolean

*Inherited from [Request](_request_.request.md).[secure](_request_.request.md#secure)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:389*

Short-hand for:

   req.protocol == 'https'

___

### signedCookies

•  **signedCookies**: any

*Inherited from [Request](_request_.request.md).[signedCookies](_request_.request.md#signedcookies)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:469*

___

### socket

•  **socket**: Socket

*Inherited from [Request](_request_.request.md).[socket](_request_.request.md#socket)*

*Defined in node_modules/@types/node/http.d.ts:301*

___

### stale

•  **stale**: boolean

*Inherited from [Request](_request_.request.md).[stale](_request_.request.md#stale)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:448*

Check if the request is stale, aka
"Last-Modified" and / or the "ETag" for the
resource has changed.

___

### statusCode

• `Optional` **statusCode**: undefined \| number

*Inherited from [Request](_request_.request.md).[statusCode](_request_.request.md#statuscode)*

*Defined in node_modules/@types/node/http.d.ts:318*

Only valid for response obtained from http.ClientRequest.

___

### statusMessage

• `Optional` **statusMessage**: undefined \| string

*Inherited from [Request](_request_.request.md).[statusMessage](_request_.request.md#statusmessage)*

*Defined in node_modules/@types/node/http.d.ts:322*

Only valid for response obtained from http.ClientRequest.

___

### subdomains

•  **subdomains**: string[]

*Inherited from [Request](_request_.request.md).[subdomains](_request_.request.md#subdomains)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:419*

Return subdomains as an array.

Subdomains are the dot-separated parts of the host before the main domain of
the app. By default, the domain of the app is assumed to be the last two
parts of the host. This can be changed by setting "subdomain offset".

For example, if the domain is "tobi.ferrets.example.com":
If "subdomain offset" is not set, req.subdomains is `["ferrets", "tobi"]`.
If "subdomain offset" is 3, req.subdomains is `["tobi"]`.

___

### trailers

•  **trailers**: { [key:string]: string \| undefined;  }

*Inherited from [Request](_request_.request.md).[trailers](_request_.request.md#trailers)*

*Defined in node_modules/@types/node/http.d.ts:304*

___

### url

•  **url**: string

*Inherited from [Request](_request_.request.md).[url](_request_.request.md#url)*

*Overrides void*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:473*

___

### user

•  **user**: [User](../classes/_entities_user_entity_.user.md)

*Defined in [lynx/request.ts:11](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/request.ts#L11)*

___

### xhr

•  **xhr**: boolean

*Inherited from [Request](_request_.request.md).[xhr](_request_.request.md#xhr)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:453*

Check if the request was an _XMLHttpRequest_.

## Methods

### [Symbol.asyncIterator]

▸ **[Symbol.asyncIterator]**(): AsyncIterableIterator<any\>

*Inherited from [Request](_request_.request.md).[[Symbol.asyncIterator]](_request_.request.md#[symbol.asynciterator])*

*Defined in node_modules/@types/node/stream.d.ts:105*

**Returns:** AsyncIterableIterator<any\>

___

### \_destroy

▸ **_destroy**(`error`: [Error](../classes/_status_error_.statuserror.md#error) \| null, `callback`: (error?: [Error](../classes/_status_error_.statuserror.md#error) \| null) => void): void

*Inherited from [Request](_request_.request.md).[_destroy](_request_.request.md#_destroy)*

*Defined in node_modules/@types/node/stream.d.ts:44*

#### Parameters:

Name | Type |
------ | ------ |
`error` | [Error](../classes/_status_error_.statuserror.md#error) \| null |
`callback` | (error?: [Error](../classes/_status_error_.statuserror.md#error) \| null) => void |

**Returns:** void

___

### \_read

▸ **_read**(`size`: number): void

*Inherited from [Request](_request_.request.md).[_read](_request_.request.md#_read)*

*Defined in node_modules/@types/node/stream.d.ts:34*

#### Parameters:

Name | Type |
------ | ------ |
`size` | number |

**Returns:** void

___

### accepts

▸ **accepts**(): string[]

*Inherited from [Request](_request_.request.md).[accepts](_request_.request.md#accepts)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:274*

Check if the given `type(s)` is acceptable, returning
the best match when true, otherwise `undefined`, in which
case you should respond with 406 "Not Acceptable".

The `type` value may be a single mime type string
such as "application/json", the extension name
such as "json", a comma-delimted list such as "json, html, text/plain",
or an array `["json", "html", "text/plain"]`. When a list
or array is given the _best_ match, if any is returned.

Examples:

    // Accept: text/html
    req.accepts('html');
    // => "html"

    // Accept: text/*, application/json
    req.accepts('html');
    // => "html"
    req.accepts('text/html');
    // => "text/html"
    req.accepts('json, text');
    // => "json"
    req.accepts('application/json');
    // => "application/json"

    // Accept: text/*, application/json
    req.accepts('image/png');
    req.accepts('png');
    // => undefined

    // Accept: text/*;q=.5, application/json
    req.accepts(['html', 'json']);
    req.accepts('html, json');
    // => "json"

**Returns:** string[]

▸ **accepts**(`type`: string): string \| false

*Inherited from [Request](_request_.request.md).[accepts](_request_.request.md#accepts)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:275*

#### Parameters:

Name | Type |
------ | ------ |
`type` | string |

**Returns:** string \| false

▸ **accepts**(`type`: string[]): string \| false

*Inherited from [Request](_request_.request.md).[accepts](_request_.request.md#accepts)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:276*

#### Parameters:

Name | Type |
------ | ------ |
`type` | string[] |

**Returns:** string \| false

▸ **accepts**(...`type`: string[]): string \| false

*Inherited from [Request](_request_.request.md).[accepts](_request_.request.md#accepts)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:277*

#### Parameters:

Name | Type |
------ | ------ |
`...type` | string[] |

**Returns:** string \| false

___

### acceptsCharsets

▸ **acceptsCharsets**(): string[]

*Inherited from [Request](_request_.request.md).[acceptsCharsets](_request_.request.md#acceptscharsets)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:286*

Returns the first accepted charset of the specified character sets,
based on the request's Accept-Charset HTTP header field.
If none of the specified charsets is accepted, returns false.

For more information, or if you have issues or concerns, see accepts.

**Returns:** string[]

▸ **acceptsCharsets**(`charset`: string): string \| false

*Inherited from [Request](_request_.request.md).[acceptsCharsets](_request_.request.md#acceptscharsets)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:287*

#### Parameters:

Name | Type |
------ | ------ |
`charset` | string |

**Returns:** string \| false

▸ **acceptsCharsets**(`charset`: string[]): string \| false

*Inherited from [Request](_request_.request.md).[acceptsCharsets](_request_.request.md#acceptscharsets)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:288*

#### Parameters:

Name | Type |
------ | ------ |
`charset` | string[] |

**Returns:** string \| false

▸ **acceptsCharsets**(...`charset`: string[]): string \| false

*Inherited from [Request](_request_.request.md).[acceptsCharsets](_request_.request.md#acceptscharsets)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:289*

#### Parameters:

Name | Type |
------ | ------ |
`...charset` | string[] |

**Returns:** string \| false

___

### acceptsEncodings

▸ **acceptsEncodings**(): string[]

*Inherited from [Request](_request_.request.md).[acceptsEncodings](_request_.request.md#acceptsencodings)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:298*

Returns the first accepted encoding of the specified encodings,
based on the request's Accept-Encoding HTTP header field.
If none of the specified encodings is accepted, returns false.

For more information, or if you have issues or concerns, see accepts.

**Returns:** string[]

▸ **acceptsEncodings**(`encoding`: string): string \| false

*Inherited from [Request](_request_.request.md).[acceptsEncodings](_request_.request.md#acceptsencodings)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:299*

#### Parameters:

Name | Type |
------ | ------ |
`encoding` | string |

**Returns:** string \| false

▸ **acceptsEncodings**(`encoding`: string[]): string \| false

*Inherited from [Request](_request_.request.md).[acceptsEncodings](_request_.request.md#acceptsencodings)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:300*

#### Parameters:

Name | Type |
------ | ------ |
`encoding` | string[] |

**Returns:** string \| false

▸ **acceptsEncodings**(...`encoding`: string[]): string \| false

*Inherited from [Request](_request_.request.md).[acceptsEncodings](_request_.request.md#acceptsencodings)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:301*

#### Parameters:

Name | Type |
------ | ------ |
`...encoding` | string[] |

**Returns:** string \| false

___

### acceptsLanguages

▸ **acceptsLanguages**(): string[]

*Inherited from [Request](_request_.request.md).[acceptsLanguages](_request_.request.md#acceptslanguages)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:310*

Returns the first accepted language of the specified languages,
based on the request's Accept-Language HTTP header field.
If none of the specified languages is accepted, returns false.

For more information, or if you have issues or concerns, see accepts.

**Returns:** string[]

▸ **acceptsLanguages**(`lang`: string): string \| false

*Inherited from [Request](_request_.request.md).[acceptsLanguages](_request_.request.md#acceptslanguages)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:311*

#### Parameters:

Name | Type |
------ | ------ |
`lang` | string |

**Returns:** string \| false

▸ **acceptsLanguages**(`lang`: string[]): string \| false

*Inherited from [Request](_request_.request.md).[acceptsLanguages](_request_.request.md#acceptslanguages)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:312*

#### Parameters:

Name | Type |
------ | ------ |
`lang` | string[] |

**Returns:** string \| false

▸ **acceptsLanguages**(...`lang`: string[]): string \| false

*Inherited from [Request](_request_.request.md).[acceptsLanguages](_request_.request.md#acceptslanguages)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:313*

#### Parameters:

Name | Type |
------ | ------ |
`...lang` | string[] |

**Returns:** string \| false

___

### addListener

▸ **addListener**(`event`: \"close\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[addListener](_request_.request.md#addlistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:56*

Event emitter
The defined events on documents including:
1. close
2. data
3. end
4. readable
5. error

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"close\" |
`listener` | () => void |

**Returns:** this

▸ **addListener**(`event`: \"data\", `listener`: (chunk: any) => void): this

*Inherited from [Request](_request_.request.md).[addListener](_request_.request.md#addlistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:57*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"data\" |
`listener` | (chunk: any) => void |

**Returns:** this

▸ **addListener**(`event`: \"end\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[addListener](_request_.request.md#addlistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:58*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"end\" |
`listener` | () => void |

**Returns:** this

▸ **addListener**(`event`: \"readable\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[addListener](_request_.request.md#addlistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:59*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"readable\" |
`listener` | () => void |

**Returns:** this

▸ **addListener**(`event`: \"error\", `listener`: (err: [Error](../classes/_status_error_.statuserror.md#error)) => void): this

*Inherited from [Request](_request_.request.md).[addListener](_request_.request.md#addlistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:60*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"error\" |
`listener` | (err: [Error](../classes/_status_error_.statuserror.md#error)) => void |

**Returns:** this

▸ **addListener**(`event`: string \| symbol, `listener`: (...args: any[]) => void): this

*Inherited from [Request](_request_.request.md).[addListener](_request_.request.md#addlistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:61*

#### Parameters:

Name | Type |
------ | ------ |
`event` | string \| symbol |
`listener` | (...args: any[]) => void |

**Returns:** this

___

### destroy

▸ **destroy**(`error?`: [Error](../classes/_status_error_.statuserror.md#error)): void

*Inherited from [Request](_request_.request.md).[destroy](_request_.request.md#destroy)*

*Overrides void*

*Defined in node_modules/@types/node/http.d.ts:323*

#### Parameters:

Name | Type |
------ | ------ |
`error?` | [Error](../classes/_status_error_.statuserror.md#error) |

**Returns:** void

___

### emit

▸ **emit**(`event`: \"close\"): boolean

*Inherited from [Request](_request_.request.md).[emit](_request_.request.md#emit)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:63*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"close\" |

**Returns:** boolean

▸ **emit**(`event`: \"data\", `chunk`: any): boolean

*Inherited from [Request](_request_.request.md).[emit](_request_.request.md#emit)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:64*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"data\" |
`chunk` | any |

**Returns:** boolean

▸ **emit**(`event`: \"end\"): boolean

*Inherited from [Request](_request_.request.md).[emit](_request_.request.md#emit)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:65*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"end\" |

**Returns:** boolean

▸ **emit**(`event`: \"readable\"): boolean

*Inherited from [Request](_request_.request.md).[emit](_request_.request.md#emit)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:66*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"readable\" |

**Returns:** boolean

▸ **emit**(`event`: \"error\", `err`: [Error](../classes/_status_error_.statuserror.md#error)): boolean

*Inherited from [Request](_request_.request.md).[emit](_request_.request.md#emit)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:67*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"error\" |
`err` | [Error](../classes/_status_error_.statuserror.md#error) |

**Returns:** boolean

▸ **emit**(`event`: string \| symbol, ...`args`: any[]): boolean

*Inherited from [Request](_request_.request.md).[emit](_request_.request.md#emit)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:68*

#### Parameters:

Name | Type |
------ | ------ |
`event` | string \| symbol |
`...args` | any[] |

**Returns:** boolean

___

### eventNames

▸ **eventNames**(): [Array](_app_.__global.array.md)<string \| symbol\>

*Inherited from [Request](_request_.request.md).[eventNames](_request_.request.md#eventnames)*

*Defined in node_modules/@types/node/globals.d.ts:556*

**Returns:** [Array](_app_.__global.array.md)<string \| symbol\>

___

### get

▸ **get**(`name`: \"set-cookie\"): string[] \| undefined

*Inherited from [Request](_request_.request.md).[get](_request_.request.md#get)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:231*

Return request header.

The `Referrer` header field is special-cased,
both `Referrer` and `Referer` are interchangeable.

Examples:

    req.get('Content-Type');
    // => "text/plain"

    req.get('content-type');
    // => "text/plain"

    req.get('Something');
    // => undefined

Aliased as `req.header()`.

#### Parameters:

Name | Type |
------ | ------ |
`name` | \"set-cookie\" |

**Returns:** string[] \| undefined

▸ **get**(`name`: string): string \| undefined

*Inherited from [Request](_request_.request.md).[get](_request_.request.md#get)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:232*

#### Parameters:

Name | Type |
------ | ------ |
`name` | string |

**Returns:** string \| undefined

___

### getMaxListeners

▸ **getMaxListeners**(): number

*Inherited from [Request](_request_.request.md).[getMaxListeners](_request_.request.md#getmaxlisteners)*

*Defined in node_modules/@types/node/globals.d.ts:548*

**Returns:** number

___

### header

▸ **header**(`name`: \"set-cookie\"): string[] \| undefined

*Inherited from [Request](_request_.request.md).[header](_request_.request.md#header)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:234*

#### Parameters:

Name | Type |
------ | ------ |
`name` | \"set-cookie\" |

**Returns:** string[] \| undefined

▸ **header**(`name`: string): string \| undefined

*Inherited from [Request](_request_.request.md).[header](_request_.request.md#header)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:235*

#### Parameters:

Name | Type |
------ | ------ |
`name` | string |

**Returns:** string \| undefined

___

### is

▸ **is**(`type`: string \| string[]): string \| false \| null

*Inherited from [Request](_request_.request.md).[is](_request_.request.md#is)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:372*

Check if the incoming request contains the "Content-Type"
header field, and it contains the give mime `type`.

Examples:

     // With Content-Type: text/html; charset=utf-8
     req.is('html');
     req.is('text/html');
     req.is('text/*');
     // => true

     // When Content-Type is application/json
     req.is('json');
     req.is('application/json');
     req.is('application/*');
     // => true

     req.is('html');
     // => false

#### Parameters:

Name | Type |
------ | ------ |
`type` | string \| string[] |

**Returns:** string \| false \| null

___

### isPaused

▸ **isPaused**(): boolean

*Inherited from [Request](_request_.request.md).[isPaused](_request_.request.md#ispaused)*

*Defined in node_modules/@types/node/stream.d.ts:39*

**Returns:** boolean

___

### listenerCount

▸ **listenerCount**(`type`: string \| symbol): number

*Inherited from [Request](_request_.request.md).[listenerCount](_request_.request.md#listenercount)*

*Defined in node_modules/@types/node/globals.d.ts:552*

#### Parameters:

Name | Type |
------ | ------ |
`type` | string \| symbol |

**Returns:** number

___

### listeners

▸ **listeners**(`event`: string \| symbol): Function[]

*Inherited from [Request](_request_.request.md).[listeners](_request_.request.md#listeners)*

*Defined in node_modules/@types/node/globals.d.ts:549*

#### Parameters:

Name | Type |
------ | ------ |
`event` | string \| symbol |

**Returns:** Function[]

___

### off

▸ **off**(`event`: string \| symbol, `listener`: (...args: any[]) => void): this

*Inherited from [Request](_request_.request.md).[off](_request_.request.md#off)*

*Defined in node_modules/@types/node/globals.d.ts:545*

#### Parameters:

Name | Type |
------ | ------ |
`event` | string \| symbol |
`listener` | (...args: any[]) => void |

**Returns:** this

___

### on

▸ **on**(`event`: \"close\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[on](_request_.request.md#on)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:70*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"close\" |
`listener` | () => void |

**Returns:** this

▸ **on**(`event`: \"data\", `listener`: (chunk: any) => void): this

*Inherited from [Request](_request_.request.md).[on](_request_.request.md#on)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:71*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"data\" |
`listener` | (chunk: any) => void |

**Returns:** this

▸ **on**(`event`: \"end\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[on](_request_.request.md#on)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:72*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"end\" |
`listener` | () => void |

**Returns:** this

▸ **on**(`event`: \"readable\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[on](_request_.request.md#on)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:73*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"readable\" |
`listener` | () => void |

**Returns:** this

▸ **on**(`event`: \"error\", `listener`: (err: [Error](../classes/_status_error_.statuserror.md#error)) => void): this

*Inherited from [Request](_request_.request.md).[on](_request_.request.md#on)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:74*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"error\" |
`listener` | (err: [Error](../classes/_status_error_.statuserror.md#error)) => void |

**Returns:** this

▸ **on**(`event`: string \| symbol, `listener`: (...args: any[]) => void): this

*Inherited from [Request](_request_.request.md).[on](_request_.request.md#on)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:75*

#### Parameters:

Name | Type |
------ | ------ |
`event` | string \| symbol |
`listener` | (...args: any[]) => void |

**Returns:** this

___

### once

▸ **once**(`event`: \"close\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[once](_request_.request.md#once)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:77*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"close\" |
`listener` | () => void |

**Returns:** this

▸ **once**(`event`: \"data\", `listener`: (chunk: any) => void): this

*Inherited from [Request](_request_.request.md).[once](_request_.request.md#once)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:78*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"data\" |
`listener` | (chunk: any) => void |

**Returns:** this

▸ **once**(`event`: \"end\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[once](_request_.request.md#once)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:79*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"end\" |
`listener` | () => void |

**Returns:** this

▸ **once**(`event`: \"readable\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[once](_request_.request.md#once)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:80*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"readable\" |
`listener` | () => void |

**Returns:** this

▸ **once**(`event`: \"error\", `listener`: (err: [Error](../classes/_status_error_.statuserror.md#error)) => void): this

*Inherited from [Request](_request_.request.md).[once](_request_.request.md#once)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:81*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"error\" |
`listener` | (err: [Error](../classes/_status_error_.statuserror.md#error)) => void |

**Returns:** this

▸ **once**(`event`: string \| symbol, `listener`: (...args: any[]) => void): this

*Inherited from [Request](_request_.request.md).[once](_request_.request.md#once)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:82*

#### Parameters:

Name | Type |
------ | ------ |
`event` | string \| symbol |
`listener` | (...args: any[]) => void |

**Returns:** this

___

### param

▸ **param**(`name`: string, `defaultValue?`: any): string

*Inherited from [Request](_request_.request.md).[param](_request_.request.md#param)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:349*

**`deprecated`** since 4.11 Use either req.params, req.body or req.query, as applicable.

Return the value of param `name` when present or `defaultValue`.

 - Checks route placeholders, ex: _/user/:id_
 - Checks body params, ex: id=12, {"id":12}
 - Checks query string params, ex: ?id=12

To utilize request bodies, `req.body`
should be an object. This can be done by using
the `connect.bodyParser()` middleware.

#### Parameters:

Name | Type |
------ | ------ |
`name` | string |
`defaultValue?` | any |

**Returns:** string

___

### pause

▸ **pause**(): this

*Inherited from [Request](_request_.request.md).[pause](_request_.request.md#pause)*

*Defined in node_modules/@types/node/stream.d.ts:37*

**Returns:** this

___

### pipe

▸ **pipe**<T\>(`destination`: T, `options?`: undefined \| { end?: undefined \| false \| true  }): T

*Inherited from [Request](_request_.request.md).[pipe](_request_.request.md#pipe)*

*Defined in node_modules/@types/node/stream.d.ts:5*

#### Type parameters:

Name | Type |
------ | ------ |
`T` | WritableStream |

#### Parameters:

Name | Type |
------ | ------ |
`destination` | T |
`options?` | undefined \| { end?: undefined \| false \| true  } |

**Returns:** T

___

### prependListener

▸ **prependListener**(`event`: \"close\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[prependListener](_request_.request.md#prependlistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:84*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"close\" |
`listener` | () => void |

**Returns:** this

▸ **prependListener**(`event`: \"data\", `listener`: (chunk: any) => void): this

*Inherited from [Request](_request_.request.md).[prependListener](_request_.request.md#prependlistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:85*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"data\" |
`listener` | (chunk: any) => void |

**Returns:** this

▸ **prependListener**(`event`: \"end\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[prependListener](_request_.request.md#prependlistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:86*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"end\" |
`listener` | () => void |

**Returns:** this

▸ **prependListener**(`event`: \"readable\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[prependListener](_request_.request.md#prependlistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:87*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"readable\" |
`listener` | () => void |

**Returns:** this

▸ **prependListener**(`event`: \"error\", `listener`: (err: [Error](../classes/_status_error_.statuserror.md#error)) => void): this

*Inherited from [Request](_request_.request.md).[prependListener](_request_.request.md#prependlistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:88*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"error\" |
`listener` | (err: [Error](../classes/_status_error_.statuserror.md#error)) => void |

**Returns:** this

▸ **prependListener**(`event`: string \| symbol, `listener`: (...args: any[]) => void): this

*Inherited from [Request](_request_.request.md).[prependListener](_request_.request.md#prependlistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:89*

#### Parameters:

Name | Type |
------ | ------ |
`event` | string \| symbol |
`listener` | (...args: any[]) => void |

**Returns:** this

___

### prependOnceListener

▸ **prependOnceListener**(`event`: \"close\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[prependOnceListener](_request_.request.md#prependoncelistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:91*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"close\" |
`listener` | () => void |

**Returns:** this

▸ **prependOnceListener**(`event`: \"data\", `listener`: (chunk: any) => void): this

*Inherited from [Request](_request_.request.md).[prependOnceListener](_request_.request.md#prependoncelistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:92*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"data\" |
`listener` | (chunk: any) => void |

**Returns:** this

▸ **prependOnceListener**(`event`: \"end\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[prependOnceListener](_request_.request.md#prependoncelistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:93*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"end\" |
`listener` | () => void |

**Returns:** this

▸ **prependOnceListener**(`event`: \"readable\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[prependOnceListener](_request_.request.md#prependoncelistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:94*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"readable\" |
`listener` | () => void |

**Returns:** this

▸ **prependOnceListener**(`event`: \"error\", `listener`: (err: [Error](../classes/_status_error_.statuserror.md#error)) => void): this

*Inherited from [Request](_request_.request.md).[prependOnceListener](_request_.request.md#prependoncelistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:95*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"error\" |
`listener` | (err: [Error](../classes/_status_error_.statuserror.md#error)) => void |

**Returns:** this

▸ **prependOnceListener**(`event`: string \| symbol, `listener`: (...args: any[]) => void): this

*Inherited from [Request](_request_.request.md).[prependOnceListener](_request_.request.md#prependoncelistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:96*

#### Parameters:

Name | Type |
------ | ------ |
`event` | string \| symbol |
`listener` | (...args: any[]) => void |

**Returns:** this

___

### push

▸ **push**(`chunk`: any, `encoding?`: undefined \| string): boolean

*Inherited from [Request](_request_.request.md).[push](_request_.request.md#push)*

*Defined in node_modules/@types/node/stream.d.ts:43*

#### Parameters:

Name | Type |
------ | ------ |
`chunk` | any |
`encoding?` | undefined \| string |

**Returns:** boolean

___

### range

▸ **range**(`size`: number, `options?`: RangeParserOptions): RangeParserRanges \| RangeParserResult \| undefined

*Inherited from [Request](_request_.request.md).[range](_request_.request.md#range)*

*Defined in node_modules/@types/express-serve-static-core/index.d.ts:328*

Parse Range header field, capping to the given `size`.

Unspecified ranges such as "0-" require knowledge of your resource length. In
the case of a byte range this is of course the total number of bytes.
If the Range header field is not given `undefined` is returned.
If the Range header field is given, return value is a result of range-parser.
See more ./types/range-parser/index.d.ts

NOTE: remember that ranges are inclusive, so for example "Range: users=0-3"
should respond with 4 users when available, not 3.

#### Parameters:

Name | Type |
------ | ------ |
`size` | number |
`options?` | RangeParserOptions |

**Returns:** RangeParserRanges \| RangeParserResult \| undefined

___

### rawListeners

▸ **rawListeners**(`event`: string \| symbol): Function[]

*Inherited from [Request](_request_.request.md).[rawListeners](_request_.request.md#rawlisteners)*

*Defined in node_modules/@types/node/globals.d.ts:550*

#### Parameters:

Name | Type |
------ | ------ |
`event` | string \| symbol |

**Returns:** Function[]

___

### read

▸ **read**(`size?`: undefined \| number): any

*Inherited from [Request](_request_.request.md).[read](_request_.request.md#read)*

*Defined in node_modules/@types/node/stream.d.ts:35*

#### Parameters:

Name | Type |
------ | ------ |
`size?` | undefined \| number |

**Returns:** any

___

### removeAllListeners

▸ **removeAllListeners**(`event?`: string \| symbol): this

*Inherited from [Request](_request_.request.md).[removeAllListeners](_request_.request.md#removealllisteners)*

*Defined in node_modules/@types/node/globals.d.ts:546*

#### Parameters:

Name | Type |
------ | ------ |
`event?` | string \| symbol |

**Returns:** this

___

### removeListener

▸ **removeListener**(`event`: \"close\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[removeListener](_request_.request.md#removelistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:98*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"close\" |
`listener` | () => void |

**Returns:** this

▸ **removeListener**(`event`: \"data\", `listener`: (chunk: any) => void): this

*Inherited from [Request](_request_.request.md).[removeListener](_request_.request.md#removelistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:99*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"data\" |
`listener` | (chunk: any) => void |

**Returns:** this

▸ **removeListener**(`event`: \"end\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[removeListener](_request_.request.md#removelistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:100*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"end\" |
`listener` | () => void |

**Returns:** this

▸ **removeListener**(`event`: \"readable\", `listener`: () => void): this

*Inherited from [Request](_request_.request.md).[removeListener](_request_.request.md#removelistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:101*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"readable\" |
`listener` | () => void |

**Returns:** this

▸ **removeListener**(`event`: \"error\", `listener`: (err: [Error](../classes/_status_error_.statuserror.md#error)) => void): this

*Inherited from [Request](_request_.request.md).[removeListener](_request_.request.md#removelistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:102*

#### Parameters:

Name | Type |
------ | ------ |
`event` | \"error\" |
`listener` | (err: [Error](../classes/_status_error_.statuserror.md#error)) => void |

**Returns:** this

▸ **removeListener**(`event`: string \| symbol, `listener`: (...args: any[]) => void): this

*Inherited from [Request](_request_.request.md).[removeListener](_request_.request.md#removelistener)*

*Overrides void*

*Defined in node_modules/@types/node/stream.d.ts:103*

#### Parameters:

Name | Type |
------ | ------ |
`event` | string \| symbol |
`listener` | (...args: any[]) => void |

**Returns:** this

___

### resume

▸ **resume**(): this

*Inherited from [Request](_request_.request.md).[resume](_request_.request.md#resume)*

*Defined in node_modules/@types/node/stream.d.ts:38*

**Returns:** this

___

### setEncoding

▸ **setEncoding**(`encoding`: string): this

*Inherited from [Request](_request_.request.md).[setEncoding](_request_.request.md#setencoding)*

*Defined in node_modules/@types/node/stream.d.ts:36*

#### Parameters:

Name | Type |
------ | ------ |
`encoding` | string |

**Returns:** this

___

### setMaxListeners

▸ **setMaxListeners**(`n`: number): this

*Inherited from [Request](_request_.request.md).[setMaxListeners](_request_.request.md#setmaxlisteners)*

*Defined in node_modules/@types/node/globals.d.ts:547*

#### Parameters:

Name | Type |
------ | ------ |
`n` | number |

**Returns:** this

___

### setTimeout

▸ **setTimeout**(`msecs`: number, `callback?`: undefined \| () => void): this

*Inherited from [Request](_request_.request.md).[setTimeout](_request_.request.md#settimeout)*

*Defined in node_modules/@types/node/http.d.ts:306*

#### Parameters:

Name | Type |
------ | ------ |
`msecs` | number |
`callback?` | undefined \| () => void |

**Returns:** this

___

### unpipe

▸ **unpipe**(`destination?`: NodeJS.WritableStream): this

*Inherited from [Request](_request_.request.md).[unpipe](_request_.request.md#unpipe)*

*Defined in node_modules/@types/node/stream.d.ts:40*

#### Parameters:

Name | Type |
------ | ------ |
`destination?` | NodeJS.WritableStream |

**Returns:** this

___

### unshift

▸ **unshift**(`chunk`: any, `encoding?`: BufferEncoding): void

*Inherited from [Request](_request_.request.md).[unshift](_request_.request.md#unshift)*

*Defined in node_modules/@types/node/stream.d.ts:41*

#### Parameters:

Name | Type |
------ | ------ |
`chunk` | any |
`encoding?` | BufferEncoding |

**Returns:** void

___

### wrap

▸ **wrap**(`oldStream`: ReadableStream): this

*Inherited from [Request](_request_.request.md).[wrap](_request_.request.md#wrap)*

*Defined in node_modules/@types/node/stream.d.ts:42*

#### Parameters:

Name | Type |
------ | ------ |
`oldStream` | ReadableStream |

**Returns:** this

___

### from

▸ `Static`**from**(`iterable`: Iterable<any\> \| AsyncIterable<any\>, `options?`: ReadableOptions): Readable

*Inherited from [Request](_request_.request.md).[from](_request_.request.md#from)*

*Defined in node_modules/@types/node/stream.d.ts:26*

A utility method for creating Readable Streams out of iterators.

#### Parameters:

Name | Type |
------ | ------ |
`iterable` | Iterable<any\> \| AsyncIterable<any\> |
`options?` | ReadableOptions |

**Returns:** Readable
