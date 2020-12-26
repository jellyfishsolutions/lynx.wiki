**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["templating/base.function"](../modules/_templating_base_function_.md) / BaseFunction

# Class: BaseFunction

Base class for any function class.
Each function class will be automatically instantiated once.

## Hierarchy

* **BaseFunction**

## Index

### Methods

* [execute](_templating_base_function_.basefunction.md#execute)
* [safeGet](_templating_base_function_.basefunction.md#safeget)

## Methods

### execute

▸ `Abstract`**execute**(...`args`: any[]): any

*Defined in [lynx/templating/base.function.ts:22](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/templating/base.function.ts#L22)*

This method will be executed when the corresponding function needs to be executed.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`...args` | any[] | are the arguments passed to the function when executed.  |

**Returns:** any

___

### safeGet

▸ **safeGet**(`args`: any[], `index`: number): any

*Defined in [lynx/templating/base.function.ts:11](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/templating/base.function.ts#L11)*

Utility function to safe obtain an argument.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`args` | any[] | the arguments array |
`index` | number | the index of the argument to obtain  |

**Returns:** any
