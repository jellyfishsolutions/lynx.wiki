**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["simple.module"](../modules/_simple_module_.md) / SimpleModule

# Class: SimpleModule

## Hierarchy

* [BaseModule](_base_module_.basemodule.md)

  ↳ **SimpleModule**

## Index

### Accessors

* [controllers](_simple_module_.simplemodule.md#controllers)
* [entities](_simple_module_.simplemodule.md#entities)
* [middlewares](_simple_module_.simplemodule.md#middlewares)
* [migrations](_simple_module_.simplemodule.md#migrations)
* [public](_simple_module_.simplemodule.md#public)
* [templating](_simple_module_.simplemodule.md#templating)
* [translation](_simple_module_.simplemodule.md#translation)
* [views](_simple_module_.simplemodule.md#views)

### Methods

* [mount](_simple_module_.simplemodule.md#mount)
* [onDatabaseConnected](_simple_module_.simplemodule.md#ondatabaseconnected)

## Accessors

### controllers

• get **controllers**(): string

*Overrides [BaseModule](_base_module_.basemodule.md).[controllers](_base_module_.basemodule.md#controllers)*

*Defined in [lynx/simple.module.ts:4](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/simple.module.ts#L4)*

**Returns:** string

___

### entities

• get **entities**(): string

*Overrides [BaseModule](_base_module_.basemodule.md).[entities](_base_module_.basemodule.md#entities)*

*Defined in [lynx/simple.module.ts:21](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/simple.module.ts#L21)*

**Returns:** string

___

### middlewares

• get **middlewares**(): string

*Overrides [BaseModule](_base_module_.basemodule.md).[middlewares](_base_module_.basemodule.md#middlewares)*

*Defined in [lynx/simple.module.ts:7](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/simple.module.ts#L7)*

**Returns:** string

___

### migrations

• get **migrations**(): string

*Overrides [BaseModule](_base_module_.basemodule.md).[migrations](_base_module_.basemodule.md#migrations)*

*Defined in [lynx/simple.module.ts:25](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/simple.module.ts#L25)*

**Returns:** string

___

### public

• get **public**(): string

*Overrides [BaseModule](_base_module_.basemodule.md).[public](_base_module_.basemodule.md#public)*

*Defined in [lynx/simple.module.ts:17](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/simple.module.ts#L17)*

**Returns:** string

___

### templating

• get **templating**(): string

*Overrides [BaseModule](_base_module_.basemodule.md).[templating](_base_module_.basemodule.md#templating)*

*Defined in [lynx/simple.module.ts:29](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/simple.module.ts#L29)*

**Returns:** string

___

### translation

• get **translation**(): string

*Overrides [BaseModule](_base_module_.basemodule.md).[translation](_base_module_.basemodule.md#translation)*

*Defined in [lynx/simple.module.ts:10](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/simple.module.ts#L10)*

**Returns:** string

___

### views

• get **views**(): string

*Overrides [BaseModule](_base_module_.basemodule.md).[views](_base_module_.basemodule.md#views)*

*Defined in [lynx/simple.module.ts:13](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/simple.module.ts#L13)*

**Returns:** string

## Methods

### mount

▸ **mount**(`config`: [Config](../interfaces/_config_.config.md)): void

*Inherited from [BaseModule](_base_module_.basemodule.md).[mount](_base_module_.basemodule.md#mount)*

*Defined in [lynx/base.module.ts:13](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.module.ts#L13)*

#### Parameters:

Name | Type |
------ | ------ |
`config` | [Config](../interfaces/_config_.config.md) |

**Returns:** void

___

### onDatabaseConnected

▸ **onDatabaseConnected**(): void

*Inherited from [BaseModule](_base_module_.basemodule.md).[onDatabaseConnected](_base_module_.basemodule.md#ondatabaseconnected)*

*Defined in [lynx/base.module.ts:40](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.module.ts#L40)*

**Returns:** void
