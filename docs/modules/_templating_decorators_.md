**[lynx-framework](../README.md)**

> [Globals](../globals.md) / "templating/decorators"

# Module: "templating/decorators"

## Index

### Variables

* [filteringFunctions](_templating_decorators_.md#filteringfunctions)
* [globalFunctions](_templating_decorators_.md#globalfunctions)

### Functions

* [TemplateFilter](_templating_decorators_.md#templatefilter)
* [TemplateFunction](_templating_decorators_.md#templatefunction)
* [initializeTemplating](_templating_decorators_.md#initializetemplating)

## Variables

### filteringFunctions

• `Let` **filteringFunctions**: { name: string ; target: any  }[] = [] as { name: string; target: any }[]

*Defined in [lynx/templating/decorators.ts:5](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/templating/decorators.ts#L5)*

___

### globalFunctions

• `Let` **globalFunctions**: { name: string ; target: any  }[] = [] as { name: string; target: any }[]

*Defined in [lynx/templating/decorators.ts:6](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/templating/decorators.ts#L6)*

## Functions

### TemplateFilter

▸ **TemplateFilter**(`name`: string): (Anonymous function)

*Defined in [lynx/templating/decorators.ts:8](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/templating/decorators.ts#L8)*

#### Parameters:

Name | Type |
------ | ------ |
`name` | string |

**Returns:** (Anonymous function)

___

### TemplateFunction

▸ **TemplateFunction**(`name`: string): (Anonymous function)

*Defined in [lynx/templating/decorators.ts:17](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/templating/decorators.ts#L17)*

#### Parameters:

Name | Type |
------ | ------ |
`name` | string |

**Returns:** (Anonymous function)

___

### initializeTemplating

▸ **initializeTemplating**(`app`: [App](../classes/_app_.app.md)): void

*Defined in [lynx/templating/decorators.ts:26](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/templating/decorators.ts#L26)*

#### Parameters:

Name | Type |
------ | ------ |
`app` | [App](../classes/_app_.app.md) |

**Returns:** void
