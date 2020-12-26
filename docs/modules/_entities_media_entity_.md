**[lynx-framework](../README.md)**

> [Globals](../globals.md) / "entities/media.entity"

# Module: "entities/media.entity"

## Index

### Classes

* [Media](../classes/_entities_media_entity_.media.md)

### Interfaces

* [ResizeConfig](../interfaces/_entities_media_entity_.resizeconfig.md)

### Variables

* [uuid](_entities_media_entity_.md#uuid)

### Functions

* [copiedName](_entities_media_entity_.md#copiedname)
* [normalizePath](_entities_media_entity_.md#normalizepath)
* [stat](_entities_media_entity_.md#stat)

## Variables

### uuid

• `Const` **uuid**: v4 = v4

*Defined in [lynx/entities/media.entity.ts:12](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L12)*

## Functions

### copiedName

▸ **copiedName**(`name`: string): string

*Defined in [lynx/entities/media.entity.ts:267](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L267)*

#### Parameters:

Name | Type |
------ | ------ |
`name` | string |

**Returns:** string

___

### normalizePath

▸ **normalizePath**(`path`: string): string

*Defined in [lynx/entities/media.entity.ts:257](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L257)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |

**Returns:** string

___

### stat

▸ **stat**(`path`: string): Promise<Stats\>

*Defined in [lynx/entities/media.entity.ts:276](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L276)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |

**Returns:** Promise<Stats\>
