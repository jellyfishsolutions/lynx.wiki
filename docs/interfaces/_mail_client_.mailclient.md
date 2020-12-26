**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["mail-client"](../modules/_mail_client_.md) / MailClient

# Interface: MailClient

## Hierarchy

* **MailClient**

## Implemented by

* [NodemailerClient](../classes/_mail_client_.nodemailerclient.md)

## Index

### Methods

* [init](_mail_client_.mailclient.md#init)
* [sendMail](_mail_client_.mailclient.md#sendmail)
* [sendRawMail](_mail_client_.mailclient.md#sendrawmail)

## Methods

### init

▸ **init**(): Promise<void\>

*Defined in [lynx/mail-client.ts:12](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/mail-client.ts#L12)*

**Returns:** Promise<void\>

___

### sendMail

▸ **sendMail**(`req`: express.Request, `dest`: string \| string[], `subjectTemplateString`: string, `textTemplate`: string, `htmlTemplate`: string, `context`: any): Promise<boolean\>

*Defined in [lynx/mail-client.ts:41](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/mail-client.ts#L41)*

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

*Defined in [lynx/mail-client.ts:22](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/mail-client.ts#L22)*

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
