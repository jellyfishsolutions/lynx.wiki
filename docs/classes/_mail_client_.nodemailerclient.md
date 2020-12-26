**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["mail-client"](../modules/_mail_client_.md) / NodemailerClient

# Class: NodemailerClient

## Hierarchy

* **NodemailerClient**

## Implements

* [MailClient](../interfaces/_mail_client_.mailclient.md)

## Index

### Constructors

* [constructor](_mail_client_.nodemailerclient.md#constructor)

### Properties

* [guard](_mail_client_.nodemailerclient.md#guard)
* [mailClient](_mail_client_.nodemailerclient.md#mailclient)

### Methods

* [init](_mail_client_.nodemailerclient.md#init)
* [sendMail](_mail_client_.nodemailerclient.md#sendmail)
* [sendRawMail](_mail_client_.nodemailerclient.md#sendrawmail)

## Constructors

### constructor

\+ **new NodemailerClient**(): [NodemailerClient](_mail_client_.nodemailerclient.md)

*Defined in [lynx/mail-client.ts:51](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/mail-client.ts#L51)*

**Returns:** [NodemailerClient](_mail_client_.nodemailerclient.md)

## Properties

### guard

• `Private` **guard**: boolean = false

*Defined in [lynx/mail-client.ts:54](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/mail-client.ts#L54)*

___

### mailClient

• `Private` **mailClient**: Transporter

*Defined in [lynx/mail-client.ts:55](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/mail-client.ts#L55)*

## Methods

### init

▸ **init**(): Promise<void\>

*Implementation of [MailClient](../interfaces/_mail_client_.mailclient.md)*

*Defined in [lynx/mail-client.ts:57](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/mail-client.ts#L57)*

**Returns:** Promise<void\>

___

### sendMail

▸ **sendMail**(`req`: express.Request, `dest`: string \| string[], `subjectTemplateString`: string, `textTemplate`: string, `htmlTemplate`: string, `context`: any): Promise<boolean\>

*Implementation of [MailClient](../interfaces/_mail_client_.mailclient.md)*

*Defined in [lynx/mail-client.ts:130](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/mail-client.ts#L130)*

#### Parameters:

Name | Type |
------ | ------ |
`req` | express.Request |
`dest` | string \| string[] |
`subjectTemplateString` | string |
`textTemplate` | string |
`htmlTemplate` | string |
`context` | any |

**Returns:** Promise<boolean\>

___

### sendRawMail

▸ **sendRawMail**(`dest`: string \| string[], `subject`: string, `text`: string, `html`: string): Promise<boolean\>

*Implementation of [MailClient](../interfaces/_mail_client_.mailclient.md)*

*Defined in [lynx/mail-client.ts:105](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/mail-client.ts#L105)*

#### Parameters:

Name | Type |
------ | ------ |
`dest` | string \| string[] |
`subject` | string |
`text` | string |
`html` | string |

**Returns:** Promise<boolean\>
