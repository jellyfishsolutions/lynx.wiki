**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["templating/base.filter"](../modules/_templating_base_filter_.md) / BaseFilter

# Class: BaseFilter

Base class for any filtering class.
Each filter class will be automatically instantiated once.

## Hierarchy

* **BaseFilter**

## Index

### Methods

* [filter](_templating_base_filter_.basefilter.md#filter)

## Methods

### filter

▸ `Abstract`**filter**(`data`: any, ...`args`: any[]): string

*Defined in [lynx/templating/base.filter.ts:12](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/templating/base.filter.ts#L12)*

This method will be executed when the filter shell be applied.
It shell return the formatted string.

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`data` | any | the data that shall be filtered |
`...args` | any[] | additional arguments that are passed to the filter function in the template  |

**Returns:** string
