**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["datatables"](../modules/_datatables_.md) / TableConfiguration

# Class: TableConfiguration

## Hierarchy

* **TableConfiguration**

## Index

### Properties

* [\_class](_datatables_.tableconfiguration.md#_class)
* [data](_datatables_.tableconfiguration.md#data)
* [header](_datatables_.tableconfiguration.md#header)
* [ordersBy](_datatables_.tableconfiguration.md#ordersby)

### Methods

* [addClass](_datatables_.tableconfiguration.md#addclass)
* [addData](_datatables_.tableconfiguration.md#adddata)
* [addHeader](_datatables_.tableconfiguration.md#addheader)

## Properties

### \_class

•  **\_class**: string = ""

*Defined in [lynx/datatables.ts:10](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L10)*

___

### data

•  **data**: [Element](_datatables_.element.md)[][] = []

*Defined in [lynx/datatables.ts:13](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L13)*

___

### header

•  **header**: [Element](_datatables_.element.md)[] = []

*Defined in [lynx/datatables.ts:12](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L12)*

___

### ordersBy

•  **ordersBy**: Number[] = []

*Defined in [lynx/datatables.ts:11](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L11)*

## Methods

### addClass

▸ **addClass**(`_class`: string): [TableConfiguration](_datatables_.tableconfiguration.md)

*Defined in [lynx/datatables.ts:15](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L15)*

#### Parameters:

Name | Type |
------ | ------ |
`_class` | string |

**Returns:** [TableConfiguration](_datatables_.tableconfiguration.md)

___

### addData

▸ **addData**(`texts`: string[], `_classes?`: string[]): [TableConfiguration](_datatables_.tableconfiguration.md)

*Defined in [lynx/datatables.ts:26](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L26)*

#### Parameters:

Name | Type |
------ | ------ |
`texts` | string[] |
`_classes?` | string[] |

**Returns:** [TableConfiguration](_datatables_.tableconfiguration.md)

___

### addHeader

▸ **addHeader**(`text`: string, `_class?`: undefined \| string): [TableConfiguration](_datatables_.tableconfiguration.md)

*Defined in [lynx/datatables.ts:20](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L20)*

#### Parameters:

Name | Type |
------ | ------ |
`text` | string |
`_class?` | undefined \| string |

**Returns:** [TableConfiguration](_datatables_.tableconfiguration.md)
