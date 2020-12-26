**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["validate-object"](../modules/_validate_object_.md) / ValidateObject

# Class: ValidateObject<T\>

This class is used to validate an object using a given schema.
It is used by Lynx to automatically validate the body of any requests, using
the Body decorator.

## Type parameters

Name |
------ |
`T` |

## Hierarchy

* **ValidateObject**

## Index

### Constructors

* [constructor](_validate_object_.validateobject.md#constructor)

### Properties

* [\_obj](_validate_object_.validateobject.md#_obj)
* [schema](_validate_object_.validateobject.md#schema)
* [valid](_validate_object_.validateobject.md#valid)

### Accessors

* [errors](_validate_object_.validateobject.md#errors)
* [errorsMap](_validate_object_.validateobject.md#errorsmap)
* [isValid](_validate_object_.validateobject.md#isvalid)
* [obj](_validate_object_.validateobject.md#obj)

### Methods

* [validate](_validate_object_.validateobject.md#validate)

## Constructors

### constructor

\+ **new ValidateObject**(`obj`: any, `schema`: Joi.Schema, `locales`: string[]): [ValidateObject](_validate_object_.validateobject.md)

*Defined in [lynx/validate-object.ts:252](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L252)*

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`obj` | any | the object to validate |
`schema` | Joi.Schema | the schema |
`locales` | string[] | an array of available language. You can use the `req.acceptsLanguages()`  |

**Returns:** [ValidateObject](_validate_object_.validateobject.md)

## Properties

### \_obj

• `Private` **\_obj**: T

*Defined in [lynx/validate-object.ts:250](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L250)*

___

### schema

• `Private` **schema**: Joi.Schema

*Defined in [lynx/validate-object.ts:251](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L251)*

___

### valid

• `Private` **valid**: ValidationResult

*Defined in [lynx/validate-object.ts:252](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L252)*

## Accessors

### errors

• get **errors**(): [ValidationError](../interfaces/_validate_object_.validationerror.md)[]

*Defined in [lynx/validate-object.ts:301](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L301)*

Getter that returns an array of validation errors.

**Returns:** [ValidationError](../interfaces/_validate_object_.validationerror.md)[]

an array of validation errors. It can not be null.

___

### errorsMap

• get **errorsMap**(): any

*Defined in [lynx/validate-object.ts:322](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L322)*

Getter that returns a map of errors. This prop contains the save information
as the `errors` prop, but with a different format.

**Returns:** any

a map or localized errors.

___

### isValid

• get **isValid**(): boolean

*Defined in [lynx/validate-object.ts:285](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L285)*

Verify that the object respect the schema.

**Returns:** boolean

true if the object is valid, false otherwise.

___

### obj

• get **obj**(): T

*Defined in [lynx/validate-object.ts:293](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L293)*

Unwrap the object (can be valid or not!)

**Returns:** T

the unwrapped object

## Methods

### validate

▸ `Private`**validate**(`options`: any): void

*Defined in [lynx/validate-object.ts:277](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/validate-object.ts#L277)*

#### Parameters:

Name | Type |
------ | ------ |
`options` | any |

**Returns:** void
