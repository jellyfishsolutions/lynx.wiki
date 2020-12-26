**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["base.module"](../modules/_base_module_.md) / BaseModule

# Class: BaseModule

## Hierarchy

* **BaseModule**

  ↳ [SimpleModule](_simple_module_.simplemodule.md)

## Index

### Accessors

* [controllers](_base_module_.basemodule.md#controllers)
* [entities](_base_module_.basemodule.md#entities)
* [middlewares](_base_module_.basemodule.md#middlewares)
* [migrations](_base_module_.basemodule.md#migrations)
* [public](_base_module_.basemodule.md#public)
* [templating](_base_module_.basemodule.md#templating)
* [translation](_base_module_.basemodule.md#translation)
* [views](_base_module_.basemodule.md#views)

### Methods

* [mount](_base_module_.basemodule.md#mount)
* [onDatabaseConnected](_base_module_.basemodule.md#ondatabaseconnected)

## Accessors

### controllers

• get **controllers**(): string

*Defined in [lynx/base.module.ts:4](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.module.ts#L4)*

**Returns:** string

___

### entities

• get **entities**(): string

*Defined in [lynx/base.module.ts:9](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.module.ts#L9)*

**Returns:** string

___

### middlewares

• get **middlewares**(): string

*Defined in [lynx/base.module.ts:5](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.module.ts#L5)*

**Returns:** string

___

### migrations

• get **migrations**(): string

*Defined in [lynx/base.module.ts:10](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.module.ts#L10)*

**Returns:** string

___

### public

• get **public**(): string

*Defined in [lynx/base.module.ts:8](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.module.ts#L8)*

**Returns:** string

___

### templating

• get **templating**(): string

*Defined in [lynx/base.module.ts:11](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.module.ts#L11)*

**Returns:** string

___

### translation

• get **translation**(): string

*Defined in [lynx/base.module.ts:6](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.module.ts#L6)*

**Returns:** string

___

### views

• get **views**(): string

*Defined in [lynx/base.module.ts:7](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.module.ts#L7)*

**Returns:** string

## Methods

### mount

▸ **mount**(`config`: [Config](../interfaces/_config_.config.md)): void

*Defined in [lynx/base.module.ts:13](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.module.ts#L13)*

#### Parameters:

Name | Type |
------ | ------ |
`config` | [Config](../interfaces/_config_.config.md) |

**Returns:** void

___

### onDatabaseConnected

▸ **onDatabaseConnected**(): void

*Defined in [lynx/base.module.ts:40](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/base.module.ts#L40)*

**Returns:** void
