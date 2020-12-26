**[lynx-framework](../README.md)**

> [Globals](../globals.md) / "datatables"

# Module: "datatables"

## Index

### Classes

* [DatatableConfiguration](../classes/_datatables_.datatableconfiguration.md)
* [Element](../classes/_datatables_.element.md)
* [PaginationConfiguration](../classes/_datatables_.paginationconfiguration.md)
* [TableConfiguration](../classes/_datatables_.tableconfiguration.md)

### Functions

* [generateQueryValue](_datatables_.md#generatequeryvalue)
* [getUrlWithoutFilter](_datatables_.md#geturlwithoutfilter)
* [getUrlWithoutOrder](_datatables_.md#geturlwithoutorder)
* [getUrlWithoutPage](_datatables_.md#geturlwithoutpage)
* [getUrlWithoutPageOrOrder](_datatables_.md#geturlwithoutpageororder)
* [getUrlWithoutParameter](_datatables_.md#geturlwithoutparameter)

## Functions

### generateQueryValue

▸ **generateQueryValue**(`key`: string, `q`: any): string

*Defined in [lynx/datatables.ts:285](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L285)*

#### Parameters:

Name | Type |
------ | ------ |
`key` | string |
`q` | any |

**Returns:** string

___

### getUrlWithoutFilter

▸ **getUrlWithoutFilter**(`req`: Request): string

*Defined in [lynx/datatables.ts:263](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L263)*

#### Parameters:

Name | Type |
------ | ------ |
`req` | Request |

**Returns:** string

___

### getUrlWithoutOrder

▸ **getUrlWithoutOrder**(`req`: Request): string

*Defined in [lynx/datatables.ts:255](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L255)*

#### Parameters:

Name | Type |
------ | ------ |
`req` | Request |

**Returns:** string

___

### getUrlWithoutPage

▸ **getUrlWithoutPage**(`req`: Request): string

*Defined in [lynx/datatables.ts:251](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L251)*

#### Parameters:

Name | Type |
------ | ------ |
`req` | Request |

**Returns:** string

___

### getUrlWithoutPageOrOrder

▸ **getUrlWithoutPageOrOrder**(`req`: Request): string

*Defined in [lynx/datatables.ts:259](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L259)*

#### Parameters:

Name | Type |
------ | ------ |
`req` | Request |

**Returns:** string

___

### getUrlWithoutParameter

▸ **getUrlWithoutParameter**(`req`: Request, `parameters`: string[]): string

*Defined in [lynx/datatables.ts:267](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L267)*

#### Parameters:

Name | Type |
------ | ------ |
`req` | Request |
`parameters` | string[] |

**Returns:** string
