**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["datatables"](../modules/_datatables_.md) / DatatableConfiguration

# Class: DatatableConfiguration

## Hierarchy

* **DatatableConfiguration**

## Index

### Constructors

* [constructor](_datatables_.datatableconfiguration.md#constructor)

### Properties

* [\_classes](_datatables_.datatableconfiguration.md#_classes)
* [alias](_datatables_.datatableconfiguration.md#alias)
* [map](_datatables_.datatableconfiguration.md#map)
* [mapTransformers](_datatables_.datatableconfiguration.md#maptransformers)
* [pagination](_datatables_.datatableconfiguration.md#pagination)
* [repository](_datatables_.datatableconfiguration.md#repository)
* [req](_datatables_.datatableconfiguration.md#req)
* [table](_datatables_.datatableconfiguration.md#table)
* [urlNoFilter](_datatables_.datatableconfiguration.md#urlnofilter)
* [urlNoOrder](_datatables_.datatableconfiguration.md#urlnoorder)
* [urlNoPage](_datatables_.datatableconfiguration.md#urlnopage)
* [urlNoPageNoOrder](_datatables_.datatableconfiguration.md#urlnopagenoorder)

### Methods

* [addDataMap](_datatables_.datatableconfiguration.md#adddatamap)
* [addDataTransformer](_datatables_.datatableconfiguration.md#adddatatransformer)
* [addFilterBy](_datatables_.datatableconfiguration.md#addfilterby)
* [addOrderBy](_datatables_.datatableconfiguration.md#addorderby)
* [addPaginationClass](_datatables_.datatableconfiguration.md#addpaginationclass)
* [addTableClass](_datatables_.datatableconfiguration.md#addtableclass)
* [addTableHeader](_datatables_.datatableconfiguration.md#addtableheader)
* [fetchData](_datatables_.datatableconfiguration.md#fetchdata)
* [getQueryValue](_datatables_.datatableconfiguration.md#getqueryvalue)
* [setOrderBy](_datatables_.datatableconfiguration.md#setorderby)
* [setPageSize](_datatables_.datatableconfiguration.md#setpagesize)
* [setupPageRequested](_datatables_.datatableconfiguration.md#setuppagerequested)

## Constructors

### constructor

\+ **new DatatableConfiguration**(`repository`: Repository<any\>, `req`: Request, `alias?`: undefined \| string): [DatatableConfiguration](_datatables_.datatableconfiguration.md)

*Defined in [lynx/datatables.ts:76](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L76)*

#### Parameters:

Name | Type |
------ | ------ |
`repository` | Repository<any\> |
`req` | Request |
`alias?` | undefined \| string |

**Returns:** [DatatableConfiguration](_datatables_.datatableconfiguration.md)

## Properties

### \_classes

• `Private` **\_classes**: string[] = []

*Defined in [lynx/datatables.ts:73](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L73)*

___

### alias

• `Private` **alias**: string = "e"

*Defined in [lynx/datatables.ts:76](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L76)*

___

### map

• `Private` **map**: string[]

*Defined in [lynx/datatables.ts:72](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L72)*

___

### mapTransformers

• `Private` **mapTransformers**: any

*Defined in [lynx/datatables.ts:74](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L74)*

___

### pagination

• `Private` **pagination**: [PaginationConfiguration](_datatables_.paginationconfiguration.md) = new PaginationConfiguration()

*Defined in [lynx/datatables.ts:75](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L75)*

___

### repository

• `Private` **repository**: Repository<any\>

*Defined in [lynx/datatables.ts:66](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L66)*

___

### req

• `Private` **req**: Request

*Defined in [lynx/datatables.ts:67](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L67)*

___

### table

• `Private` **table**: [TableConfiguration](_datatables_.tableconfiguration.md) = new TableConfiguration()

*Defined in [lynx/datatables.ts:65](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L65)*

___

### urlNoFilter

• `Protected` **urlNoFilter**: string

*Defined in [lynx/datatables.ts:71](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L71)*

___

### urlNoOrder

• `Protected` **urlNoOrder**: string

*Defined in [lynx/datatables.ts:69](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L69)*

___

### urlNoPage

• `Protected` **urlNoPage**: string

*Defined in [lynx/datatables.ts:68](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L68)*

___

### urlNoPageNoOrder

• `Protected` **urlNoPageNoOrder**: string

*Defined in [lynx/datatables.ts:70](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L70)*

## Methods

### addDataMap

▸ **addDataMap**(`map`: string[], `_classes?`: string[]): [DatatableConfiguration](_datatables_.datatableconfiguration.md)

*Defined in [lynx/datatables.ts:108](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L108)*

#### Parameters:

Name | Type |
------ | ------ |
`map` | string[] |
`_classes?` | string[] |

**Returns:** [DatatableConfiguration](_datatables_.datatableconfiguration.md)

___

### addDataTransformer

▸ **addDataTransformer**(`label`: string, `exe`: (value: any, entity: any) => any): [DatatableConfiguration](_datatables_.datatableconfiguration.md)

*Defined in [lynx/datatables.ts:124](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L124)*

#### Parameters:

Name | Type |
------ | ------ |
`label` | string |
`exe` | (value: any, entity: any) => any |

**Returns:** [DatatableConfiguration](_datatables_.datatableconfiguration.md)

___

### addFilterBy

▸ `Private`**addFilterBy**(`query`: SelectQueryBuilder<any\>): SelectQueryBuilder<any\>

*Defined in [lynx/datatables.ts:191](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L191)*

#### Parameters:

Name | Type |
------ | ------ |
`query` | SelectQueryBuilder<any\> |

**Returns:** SelectQueryBuilder<any\>

___

### addOrderBy

▸ `Private`**addOrderBy**(`query`: SelectQueryBuilder<any\>): SelectQueryBuilder<any\>

*Defined in [lynx/datatables.ts:160](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L160)*

#### Parameters:

Name | Type |
------ | ------ |
`query` | SelectQueryBuilder<any\> |

**Returns:** SelectQueryBuilder<any\>

___

### addPaginationClass

▸ **addPaginationClass**(`_class`: string): [DatatableConfiguration](_datatables_.datatableconfiguration.md)

*Defined in [lynx/datatables.ts:132](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L132)*

#### Parameters:

Name | Type |
------ | ------ |
`_class` | string |

**Returns:** [DatatableConfiguration](_datatables_.datatableconfiguration.md)

___

### addTableClass

▸ **addTableClass**(`_class`: string): [DatatableConfiguration](_datatables_.datatableconfiguration.md)

*Defined in [lynx/datatables.ts:95](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L95)*

#### Parameters:

Name | Type |
------ | ------ |
`_class` | string |

**Returns:** [DatatableConfiguration](_datatables_.datatableconfiguration.md)

___

### addTableHeader

▸ **addTableHeader**(`text`: string, `_class?`: undefined \| string): [DatatableConfiguration](_datatables_.datatableconfiguration.md)

*Defined in [lynx/datatables.ts:100](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L100)*

#### Parameters:

Name | Type |
------ | ------ |
`text` | string |
`_class?` | undefined \| string |

**Returns:** [DatatableConfiguration](_datatables_.datatableconfiguration.md)

___

### fetchData

▸ **fetchData**(`query?`: SelectQueryBuilder<any\>): Promise<void\>

*Defined in [lynx/datatables.ts:213](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L213)*

#### Parameters:

Name | Type |
------ | ------ |
`query?` | SelectQueryBuilder<any\> |

**Returns:** Promise<void\>

___

### getQueryValue

▸ `Private`**getQueryValue**(`key`: string): any[]

*Defined in [lynx/datatables.ts:147](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L147)*

#### Parameters:

Name | Type |
------ | ------ |
`key` | string |

**Returns:** any[]

___

### setOrderBy

▸ `Private`**setOrderBy**(`column`: string, `order`: string): void

*Defined in [lynx/datatables.ts:183](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L183)*

#### Parameters:

Name | Type |
------ | ------ |
`column` | string |
`order` | string |

**Returns:** void

___

### setPageSize

▸ **setPageSize**(`size`: number): void

*Defined in [lynx/datatables.ts:91](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L91)*

#### Parameters:

Name | Type |
------ | ------ |
`size` | number |

**Returns:** void

___

### setupPageRequested

▸ `Private`**setupPageRequested**(): void

*Defined in [lynx/datatables.ts:137](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/datatables.ts#L137)*

**Returns:** void
