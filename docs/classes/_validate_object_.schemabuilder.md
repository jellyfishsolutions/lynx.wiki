**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["validate-object"](../modules/_validate_object_.md) / SchemaBuilder

# Class: SchemaBuilder

SchemaBuilder for the Joi validator.
It exposes some facility methods for some simple task,
and it also allows a complete personalization of the final result.

## Hierarchy

* **SchemaBuilder**

## Index

### Constructors

* [constructor](_validate_object_.schemabuilder.md#constructor)

### Properties

* [keys](_validate_object_.schemabuilder.md#keys)
* [lastKey](_validate_object_.schemabuilder.md#lastkey)

### Methods

* [arrayOfStrings](_validate_object_.schemabuilder.md#arrayofstrings)
* [arrayOfStringsOptional](_validate_object_.schemabuilder.md#arrayofstringsoptional)
* [build](_validate_object_.schemabuilder.md#build)
* [date](_validate_object_.schemabuilder.md#date)
* [dateOptional](_validate_object_.schemabuilder.md#dateoptional)
* [email](_validate_object_.schemabuilder.md#email)
* [emailOptional](_validate_object_.schemabuilder.md#emailoptional)
* [general](_validate_object_.schemabuilder.md#general)
* [integer](_validate_object_.schemabuilder.md#integer)
* [integerOptional](_validate_object_.schemabuilder.md#integeroptional)
* [number](_validate_object_.schemabuilder.md#number)
* [numberOptional](_validate_object_.schemabuilder.md#numberoptional)
* [password](_validate_object_.schemabuilder.md#password)
* [passwordOptional](_validate_object_.schemabuilder.md#passwordoptional)
* [string](_validate_object_.schemabuilder.md#string)
* [stringOptional](_validate_object_.schemabuilder.md#stringoptional)
* [withLabel](_validate_object_.schemabuilder.md#withlabel)

## Constructors

### constructor

\+ **new SchemaBuilder**(): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:12](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L12)*

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

## Properties

### keys

•  **keys**: any

*Defined in [lynx/validate-object.ts:11](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L11)*

___

### lastKey

•  **lastKey**: string

*Defined in [lynx/validate-object.ts:12](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L12)*

## Methods

### arrayOfStrings

▸ **arrayOfStrings**(`key`: string): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:211](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L211)*

#### Parameters:

Name | Type |
------ | ------ |
`key` | string |

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

___

### arrayOfStringsOptional

▸ **arrayOfStringsOptional**(`key`: string): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:217](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L217)*

#### Parameters:

Name | Type |
------ | ------ |
`key` | string |

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

___

### build

▸ **build**(): ObjectSchema

*Defined in [lynx/validate-object.ts:20](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L20)*

Generate the final Joi Object Schema

**Returns:** ObjectSchema

___

### date

▸ **date**(`key`: string): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:205](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L205)*

Add a required date to the Schema

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`key` | string | the key |

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

the schema builder

___

### dateOptional

▸ **dateOptional**(`key`: string): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:194](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L194)*

Add an optional date to the Schema

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`key` | string | the key |

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

the schema builder

___

### email

▸ **email**(`key`: string): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:74](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L74)*

Add a required email to the Schema

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`key` | string | the key |

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

the schema builder

___

### emailOptional

▸ **emailOptional**(`key`: string): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:85](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L85)*

Add an optional email to the Schema

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`key` | string | the key |

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

the schema builder

___

### general

▸ **general**(`key`: string, `spec`: any): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:27](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L27)*

General method, that can be used with the Joi functions

#### Parameters:

Name | Type |
------ | ------ |
`key` | string |
`spec` | any |

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

___

### integer

▸ **integer**(`key`: string, `min?`: undefined \| number, `max?`: undefined \| number): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:182](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L182)*

Add a required integer number to the Schema

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`key` | string | the key |
`min?` | undefined \| number | minimum value of the number |
`max?` | undefined \| number | maximum value of the number |

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

the schema builder

___

### integerOptional

▸ **integerOptional**(`key`: string, `min?`: undefined \| number, `max?`: undefined \| number): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:162](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L162)*

Add an optional integer number to the Schema

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`key` | string | the key |
`min?` | undefined \| number | minimum value of the number |
`max?` | undefined \| number | maximum value of the number |

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

the schema builder

___

### number

▸ **number**(`key`: string, `min?`: undefined \| number, `max?`: undefined \| number): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:148](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L148)*

Add a required number to the Schema

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`key` | string | the key |
`min?` | undefined \| number | minimum value of the number |
`max?` | undefined \| number | maximum value of the number |

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

the schema builder

___

### numberOptional

▸ **numberOptional**(`key`: string, `min?`: undefined \| number, `max?`: undefined \| number): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:128](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L128)*

Add an optional number to the Schema

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`key` | string | the key |
`min?` | undefined \| number | minimum value of the number |
`max?` | undefined \| number | maximum value of the number |

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

the schema builder

___

### password

▸ **password**(`key`: string): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:98](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L98)*

Add a required password to the Schema.
The password will be validated using the following regex:
^[0-9a-zA-Z\|\!\"\£\$\%\&\/\(\)\=\?\^\,\;\.\:\-\_\\\~]{6,}$

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`key` | string | the key |

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

the schema builder

___

### passwordOptional

▸ **passwordOptional**(`key`: string): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:114](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L114)*

Add an optional password to the Schema.
The password will be validated using the following regex:
^[0-9a-zA-Z\|\!\"\£\$\%\&\/\(\)\=\?\^\,\;\.\:\-\_\\\~]{6,}$

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`key` | string | the key |

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

the schema builder

___

### string

▸ **string**(`key`: string, `min?`: undefined \| number, `max?`: undefined \| number): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:62](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L62)*

Add a required string to the Schema

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`key` | string | the key |
`min?` | undefined \| number | minimum length of the string |
`max?` | undefined \| number | maximum length of the string |

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

the schema builder

___

### stringOptional

▸ **stringOptional**(`key`: string, `min?`: undefined \| number, `max?`: undefined \| number): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:40](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L40)*

Add an optional string to the Schema

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`key` | string | the key |
`min?` | undefined \| number | minimum length of the string |
`max?` | undefined \| number | maximum length of the string |

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

the schema builder

___

### withLabel

▸ **withLabel**(`label`: string): [SchemaBuilder](_validate_object_.schemabuilder.md)

*Defined in [lynx/validate-object.ts:228](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L228)*

Add the label to the last added key

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`label` | string | the label to use in case of error |

**Returns:** [SchemaBuilder](_validate_object_.schemabuilder.md)

the schema builder
