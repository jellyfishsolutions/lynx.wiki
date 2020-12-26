**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["entities/media.entity"](../modules/_entities_media_entity_.md) / Media

# Class: Media

## Hierarchy

* [BaseEntity](_entities_base_entity_.baseentity.md)

  ↳ **Media**

## Index

### Properties

* [\_children](_entities_media_entity_.media.md#_children)
* [createdAt](_entities_media_entity_.media.md#createdat)
* [fileName](_entities_media_entity_.media.md#filename)
* [height](_entities_media_entity_.media.md#height)
* [hiddenFields](_entities_media_entity_.media.md#hiddenfields)
* [id](_entities_media_entity_.media.md#id)
* [is\_directory](_entities_media_entity_.media.md#is_directory)
* [mimetype](_entities_media_entity_.media.md#mimetype)
* [originalName](_entities_media_entity_.media.md#originalname)
* [owner](_entities_media_entity_.media.md#owner)
* [parent](_entities_media_entity_.media.md#parent)
* [path](_entities_media_entity_.media.md#path)
* [size](_entities_media_entity_.media.md#size)
* [slug](_entities_media_entity_.media.md#slug)
* [updatedAt](_entities_media_entity_.media.md#updatedat)
* [width](_entities_media_entity_.media.md#width)
* [target](_entities_media_entity_.media.md#target)

### Accessors

* [children](_entities_media_entity_.media.md#children)
* [isDirectory](_entities_media_entity_.media.md#isdirectory)

### Methods

* [addHiddenField](_entities_media_entity_.media.md#addhiddenfield)
* [hasId](_entities_media_entity_.media.md#hasid)
* [recover](_entities_media_entity_.media.md#recover)
* [reload](_entities_media_entity_.media.md#reload)
* [remove](_entities_media_entity_.media.md#remove)
* [removeHiddenField](_entities_media_entity_.media.md#removehiddenfield)
* [resizeToNewEntity](_entities_media_entity_.media.md#resizetonewentity)
* [save](_entities_media_entity_.media.md#save)
* [serialize](_entities_media_entity_.media.md#serialize)
* [softRemove](_entities_media_entity_.media.md#softremove)
* [clear](_entities_media_entity_.media.md#clear)
* [count](_entities_media_entity_.media.md#count)
* [create](_entities_media_entity_.media.md#create)
* [createQueryBuilder](_entities_media_entity_.media.md#createquerybuilder)
* [delete](_entities_media_entity_.media.md#delete)
* [find](_entities_media_entity_.media.md#find)
* [findAndCount](_entities_media_entity_.media.md#findandcount)
* [findByIds](_entities_media_entity_.media.md#findbyids)
* [findBySlug](_entities_media_entity_.media.md#findbyslug)
* [findBySlugOrId](_entities_media_entity_.media.md#findbyslugorid)
* [findOne](_entities_media_entity_.media.md#findone)
* [findOneOrFail](_entities_media_entity_.media.md#findoneorfail)
* [findOneWithParent](_entities_media_entity_.media.md#findonewithparent)
* [getFolder](_entities_media_entity_.media.md#getfolder)
* [getId](_entities_media_entity_.media.md#getid)
* [getRepository](_entities_media_entity_.media.md#getrepository)
* [hasId](_entities_media_entity_.media.md#hasid)
* [insert](_entities_media_entity_.media.md#insert)
* [merge](_entities_media_entity_.media.md#merge)
* [mkdir](_entities_media_entity_.media.md#mkdir)
* [persist](_entities_media_entity_.media.md#persist)
* [persistTempFile](_entities_media_entity_.media.md#persisttempfile)
* [preload](_entities_media_entity_.media.md#preload)
* [query](_entities_media_entity_.media.md#query)
* [remove](_entities_media_entity_.media.md#remove)
* [save](_entities_media_entity_.media.md#save)
* [softRemove](_entities_media_entity_.media.md#softremove)
* [update](_entities_media_entity_.media.md#update)
* [useConnection](_entities_media_entity_.media.md#useconnection)

## Properties

### \_children

•  **\_children**: [Media](_entities_media_entity_.media.md)[]

*Defined in [lynx/entities/media.entity.ts:60](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L60)*

___

### createdAt

•  **createdAt**: Date

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[createdAt](_entities_base_entity_.baseentity.md#createdat)*

*Defined in [lynx/entities/base.entity.ts:8](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/base.entity.ts#L8)*

___

### fileName

•  **fileName**: string

*Defined in [lynx/entities/media.entity.ts:53](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L53)*

___

### height

•  **height**: number

*Defined in [lynx/entities/media.entity.ts:68](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L68)*

___

### hiddenFields

•  **hiddenFields**: string[] = ["owner", "\_children", "children", "parent"]

*Overrides [BaseEntity](_entities_base_entity_.baseentity.md).[hiddenFields](_entities_base_entity_.baseentity.md#hiddenfields)*

*Defined in [lynx/entities/media.entity.ts:30](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L30)*

___

### id

•  **id**: number

*Defined in [lynx/entities/media.entity.ts:32](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L32)*

___

### is\_directory

• `Private` **is\_directory**: number

*Defined in [lynx/entities/media.entity.ts:37](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L37)*

___

### mimetype

•  **mimetype**: string

*Defined in [lynx/entities/media.entity.ts:51](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L51)*

___

### originalName

•  **originalName**: string

*Defined in [lynx/entities/media.entity.ts:33](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L33)*

___

### owner

•  **owner**: [User](_entities_user_entity_.user.md)

*Defined in [lynx/entities/media.entity.ts:63](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L63)*

___

### parent

•  **parent**: [Media](_entities_media_entity_.media.md)

*Defined in [lynx/entities/media.entity.ts:57](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L57)*

___

### path

•  **path**: string

*Defined in [lynx/entities/media.entity.ts:54](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L54)*

___

### size

•  **size**: number

*Defined in [lynx/entities/media.entity.ts:52](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L52)*

___

### slug

•  **slug**: string

*Defined in [lynx/entities/media.entity.ts:35](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L35)*

___

### updatedAt

•  **updatedAt**: Date

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[updatedAt](_entities_base_entity_.baseentity.md#updatedat)*

*Defined in [lynx/entities/base.entity.ts:9](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/base.entity.ts#L9)*

___

### width

•  **width**: number

*Defined in [lynx/entities/media.entity.ts:66](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L66)*

___

### target

▪ `Static` `Readonly` **target**: Function \| string

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[target](_entities_base_entity_.baseentity.md#target)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:63*

Returns object that is managed by this repository.
If this repository manages entity from schema,
then it returns a name of that schema instead.

## Accessors

### children

• get **children**(): Promise<[Media](_entities_media_entity_.media.md)[]\>

*Defined in [lynx/entities/media.entity.ts:70](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L70)*

**Returns:** Promise<[Media](_entities_media_entity_.media.md)[]\>

___

### isDirectory

• get **isDirectory**(): boolean

*Defined in [lynx/entities/media.entity.ts:39](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L39)*

**Returns:** boolean

• set **isDirectory**(`value`: boolean): void

*Defined in [lynx/entities/media.entity.ts:43](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L43)*

#### Parameters:

Name | Type |
------ | ------ |
`value` | boolean |

**Returns:** void

## Methods

### addHiddenField

▸ **addHiddenField**(`field`: string): void

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[addHiddenField](_entities_base_entity_.baseentity.md#addhiddenfield)*

*Defined in [lynx/entities/base.entity.ts:23](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/base.entity.ts#L23)*

#### Parameters:

Name | Type |
------ | ------ |
`field` | string |

**Returns:** void

___

### hasId

▸ **hasId**(): boolean

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[hasId](_entities_base_entity_.baseentity.md#hasid)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:28*

Checks if entity has an id.
If entity composite compose ids, it will check them all.

**Returns:** boolean

___

### recover

▸ **recover**(`options?`: SaveOptions): Promise<this\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[recover](_entities_base_entity_.baseentity.md#recover)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:45*

Recovers a given entity in the database.

#### Parameters:

Name | Type |
------ | ------ |
`options?` | SaveOptions |

**Returns:** Promise<this\>

___

### reload

▸ **reload**(): Promise<void\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[reload](_entities_base_entity_.baseentity.md#reload)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:49*

Reloads entity data from the database.

**Returns:** Promise<void\>

___

### remove

▸ **remove**(): Promise<this\>

*Overrides [BaseEntity](_entities_base_entity_.baseentity.md).[remove](_entities_base_entity_.baseentity.md#remove)*

*Defined in [lynx/entities/media.entity.ts:74](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L74)*

**Returns:** Promise<this\>

___

### removeHiddenField

▸ **removeHiddenField**(`field`: string): void

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[removeHiddenField](_entities_base_entity_.baseentity.md#removehiddenfield)*

*Defined in [lynx/entities/base.entity.ts:13](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/base.entity.ts#L13)*

#### Parameters:

Name | Type |
------ | ------ |
`field` | string |

**Returns:** void

___

### resizeToNewEntity

▸ **resizeToNewEntity**(`config`: [ResizeConfig](../interfaces/_entities_media_entity_.resizeconfig.md)): Promise<[Media](_entities_media_entity_.media.md)\>

*Defined in [lynx/entities/media.entity.ts:92](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L92)*

Create a cropped image starting of the current.
The image will be placed in the same directory as the original.

#### Parameters:

Name | Type |
------ | ------ |
`config` | [ResizeConfig](../interfaces/_entities_media_entity_.resizeconfig.md) |

**Returns:** Promise<[Media](_entities_media_entity_.media.md)\>

a promise with the new @type Media

___

### save

▸ **save**(`options?`: SaveOptions): Promise<this\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[save](_entities_base_entity_.baseentity.md#save)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:33*

Saves current entity in the database.
If entity does not exist in the database then inserts, otherwise updates.

#### Parameters:

Name | Type |
------ | ------ |
`options?` | SaveOptions |

**Returns:** Promise<this\>

___

### serialize

▸ **serialize**(): any

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[serialize](_entities_base_entity_.baseentity.md#serialize)*

*Defined in [lynx/entities/base.entity.ts:34](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/base.entity.ts#L34)*

**Returns:** any

___

### softRemove

▸ **softRemove**(`options?`: SaveOptions): Promise<this\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[softRemove](_entities_base_entity_.baseentity.md#softremove)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:41*

Records the delete date of current entity.

#### Parameters:

Name | Type |
------ | ------ |
`options?` | SaveOptions |

**Returns:** Promise<this\>

___

### clear

▸ `Static`**clear**<T\>(`this`: ObjectType<T\>): Promise<void\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[clear](_entities_base_entity_.baseentity.md#clear)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:222*

Clears all the data from the given table/collection (truncates/drops it).

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |

**Returns:** Promise<void\>

___

### count

▸ `Static`**count**<T\>(`this`: ObjectType<T\>, `options?`: FindManyOptions<T\>): Promise<number\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[count](_entities_base_entity_.baseentity.md#count)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:155*

Counts entities that match given options.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`options?` | FindManyOptions<T\> |

**Returns:** Promise<number\>

▸ `Static`**count**<T\>(`this`: ObjectType<T\>, `conditions?`: FindConditions<T\>): Promise<number\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[count](_entities_base_entity_.baseentity.md#count)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:159*

Counts entities that match given conditions.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`conditions?` | FindConditions<T\> |

**Returns:** Promise<number\>

___

### create

▸ `Static`**create**<T\>(`this`: ObjectType<T\>): T

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[create](_entities_base_entity_.baseentity.md#create)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:80*

Creates a new entity instance.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |

**Returns:** T

▸ `Static`**create**<T\>(`this`: ObjectType<T\>, `entityLikeArray`: DeepPartial<T\>[]): T[]

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[create](_entities_base_entity_.baseentity.md#create)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:85*

Creates a new entities and copies all entity properties from given objects into their new entities.
Note that it copies only properties that present in entity schema.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`entityLikeArray` | DeepPartial<T\>[] |

**Returns:** T[]

▸ `Static`**create**<T\>(`this`: ObjectType<T\>, `entityLike`: DeepPartial<T\>): T

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[create](_entities_base_entity_.baseentity.md#create)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:90*

Creates a new entity instance and copies all entity properties from this object into a new entity.
Note that it copies only properties that present in entity schema.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`entityLike` | DeepPartial<T\> |

**Returns:** T

___

### createQueryBuilder

▸ `Static`**createQueryBuilder**<T\>(`this`: ObjectType<T\>, `alias?`: undefined \| string): SelectQueryBuilder<T\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[createQueryBuilder](_entities_base_entity_.baseentity.md#createquerybuilder)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:76*

Creates a new query builder that can be used to build a sql query.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`alias?` | undefined \| string |

**Returns:** SelectQueryBuilder<T\>

___

### delete

▸ `Static`**delete**<T\>(`this`: ObjectType<T\>, `criteria`: string \| string[] \| number \| number[] \| Date \| Date[] \| ObjectID \| ObjectID[] \| FindConditions<T\>, `options?`: RemoveOptions): Promise<DeleteResult\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[delete](_entities_base_entity_.baseentity.md#delete)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:151*

Deletes entities by a given criteria.
Unlike remove method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient DELETE query.
Does not check if entity exist in the database.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`criteria` | string \| string[] \| number \| number[] \| Date \| Date[] \| ObjectID \| ObjectID[] \| FindConditions<T\> |
`options?` | RemoveOptions |

**Returns:** Promise<DeleteResult\>

___

### find

▸ `Static`**find**<T\>(`this`: ObjectType<T\>, `options?`: FindManyOptions<T\>): Promise<T[]\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[find](_entities_base_entity_.baseentity.md#find)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:163*

Finds entities that match given options.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`options?` | FindManyOptions<T\> |

**Returns:** Promise<T[]\>

▸ `Static`**find**<T\>(`this`: ObjectType<T\>, `conditions?`: FindConditions<T\>): Promise<T[]\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[find](_entities_base_entity_.baseentity.md#find)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:167*

Finds entities that match given conditions.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`conditions?` | FindConditions<T\> |

**Returns:** Promise<T[]\>

___

### findAndCount

▸ `Static`**findAndCount**<T\>(`this`: ObjectType<T\>, `options?`: FindManyOptions<T\>): Promise<[T[], number]\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[findAndCount](_entities_base_entity_.baseentity.md#findandcount)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:173*

Finds entities that match given find options.
Also counts all entities that match given conditions,
but ignores pagination settings (from and take options).

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`options?` | FindManyOptions<T\> |

**Returns:** Promise<[T[], number]\>

▸ `Static`**findAndCount**<T\>(`this`: ObjectType<T\>, `conditions?`: FindConditions<T\>): Promise<[T[], number]\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[findAndCount](_entities_base_entity_.baseentity.md#findandcount)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:179*

Finds entities that match given conditions.
Also counts all entities that match given conditions,
but ignores pagination settings (from and take options).

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`conditions?` | FindConditions<T\> |

**Returns:** Promise<[T[], number]\>

___

### findByIds

▸ `Static`**findByIds**<T\>(`this`: ObjectType<T\>, `ids`: any[], `options?`: FindManyOptions<T\>): Promise<T[]\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[findByIds](_entities_base_entity_.baseentity.md#findbyids)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:184*

Finds entities by ids.
Optionally find options can be applied.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`ids` | any[] |
`options?` | FindManyOptions<T\> |

**Returns:** Promise<T[]\>

▸ `Static`**findByIds**<T\>(`this`: ObjectType<T\>, `ids`: any[], `conditions?`: FindConditions<T\>): Promise<T[]\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[findByIds](_entities_base_entity_.baseentity.md#findbyids)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:189*

Finds entities by ids.
Optionally conditions can be applied.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`ids` | any[] |
`conditions?` | FindConditions<T\> |

**Returns:** Promise<T[]\>

___

### findBySlug

▸ `Static`**findBySlug**(`slug`: string): Promise<[Media](_entities_media_entity_.media.md) \| undefined\>

*Defined in [lynx/entities/media.entity.ts:240](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L240)*

#### Parameters:

Name | Type |
------ | ------ |
`slug` | string |

**Returns:** Promise<[Media](_entities_media_entity_.media.md) \| undefined\>

___

### findBySlugOrId

▸ `Static`**findBySlugOrId**(`key`: string): Promise<[Media](_entities_media_entity_.media.md) \| undefined\>

*Defined in [lynx/entities/media.entity.ts:244](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L244)*

#### Parameters:

Name | Type |
------ | ------ |
`key` | string |

**Returns:** Promise<[Media](_entities_media_entity_.media.md) \| undefined\>

___

### findOne

▸ `Static`**findOne**<T\>(`this`: ObjectType<T\>, `id?`: string \| number \| Date \| ObjectID, `options?`: FindOneOptions<T\>): Promise<T \| undefined\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[findOne](_entities_base_entity_.baseentity.md#findone)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:193*

Finds first entity that matches given options.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`id?` | string \| number \| Date \| ObjectID |
`options?` | FindOneOptions<T\> |

**Returns:** Promise<T \| undefined\>

▸ `Static`**findOne**<T\>(`this`: ObjectType<T\>, `options?`: FindOneOptions<T\>): Promise<T \| undefined\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[findOne](_entities_base_entity_.baseentity.md#findone)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:197*

Finds first entity that matches given options.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`options?` | FindOneOptions<T\> |

**Returns:** Promise<T \| undefined\>

▸ `Static`**findOne**<T\>(`this`: ObjectType<T\>, `conditions?`: FindConditions<T\>, `options?`: FindOneOptions<T\>): Promise<T \| undefined\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[findOne](_entities_base_entity_.baseentity.md#findone)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:201*

Finds first entity that matches given conditions.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`conditions?` | FindConditions<T\> |
`options?` | FindOneOptions<T\> |

**Returns:** Promise<T \| undefined\>

___

### findOneOrFail

▸ `Static`**findOneOrFail**<T\>(`this`: ObjectType<T\>, `id?`: string \| number \| Date \| ObjectID, `options?`: FindOneOptions<T\>): Promise<T\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[findOneOrFail](_entities_base_entity_.baseentity.md#findoneorfail)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:205*

Finds first entity that matches given options.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`id?` | string \| number \| Date \| ObjectID |
`options?` | FindOneOptions<T\> |

**Returns:** Promise<T\>

▸ `Static`**findOneOrFail**<T\>(`this`: ObjectType<T\>, `options?`: FindOneOptions<T\>): Promise<T\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[findOneOrFail](_entities_base_entity_.baseentity.md#findoneorfail)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:209*

Finds first entity that matches given options.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`options?` | FindOneOptions<T\> |

**Returns:** Promise<T\>

▸ `Static`**findOneOrFail**<T\>(`this`: ObjectType<T\>, `conditions?`: FindConditions<T\>, `options?`: FindOneOptions<T\>): Promise<T\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[findOneOrFail](_entities_base_entity_.baseentity.md#findoneorfail)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:213*

Finds first entity that matches given conditions.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`conditions?` | FindConditions<T\> |
`options?` | FindOneOptions<T\> |

**Returns:** Promise<T\>

___

### findOneWithParent

▸ `Static`**findOneWithParent**(`id`: number): Promise<[Media](_entities_media_entity_.media.md) \| undefined\>

*Defined in [lynx/entities/media.entity.ts:252](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L252)*

#### Parameters:

Name | Type |
------ | ------ |
`id` | number |

**Returns:** Promise<[Media](_entities_media_entity_.media.md) \| undefined\>

___

### getFolder

▸ `Static`**getFolder**(`path`: string): Promise<[Media](_entities_media_entity_.media.md) \| undefined\>

*Defined in [lynx/entities/media.entity.ts:222](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L222)*

#### Parameters:

Name | Type |
------ | ------ |
`path` | string |

**Returns:** Promise<[Media](_entities_media_entity_.media.md) \| undefined\>

___

### getId

▸ `Static`**getId**<T\>(`this`: ObjectType<T\>, `entity`: T): any

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[getId](_entities_base_entity_.baseentity.md#getid)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:72*

Gets entity mixed id.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`entity` | T |

**Returns:** any

___

### getRepository

▸ `Static`**getRepository**<T\>(`this`: ObjectType<T\>): Repository<T\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[getRepository](_entities_base_entity_.baseentity.md#getrepository)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:57*

Gets current entity's Repository.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |

**Returns:** Repository<T\>

___

### hasId

▸ `Static`**hasId**(`entity`: BaseEntity): boolean

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[hasId](_entities_base_entity_.baseentity.md#hasid)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:68*

Checks entity has an id.
If entity composite compose ids, it will check them all.

#### Parameters:

Name | Type |
------ | ------ |
`entity` | BaseEntity |

**Returns:** boolean

___

### insert

▸ `Static`**insert**<T\>(`this`: ObjectType<T\>, `entity`: QueryDeepPartialEntity<T\> \| QueryDeepPartialEntity<T\>[], `options?`: SaveOptions): Promise<InsertResult\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[insert](_entities_base_entity_.baseentity.md#insert)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:137*

Inserts a given entity into the database.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient INSERT query.
Does not check if entity exist in the database, so query will fail if duplicate entity is being inserted.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`entity` | QueryDeepPartialEntity<T\> \| QueryDeepPartialEntity<T\>[] |
`options?` | SaveOptions |

**Returns:** Promise<InsertResult\>

___

### merge

▸ `Static`**merge**<T\>(`this`: ObjectType<T\>, `mergeIntoEntity`: T, ...`entityLikes`: DeepPartial<T\>[]): T

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[merge](_entities_base_entity_.baseentity.md#merge)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:94*

Merges multiple entities (or entity-like objects) into a given entity.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`mergeIntoEntity` | T |
`...entityLikes` | DeepPartial<T\>[] |

**Returns:** T

___

### mkdir

▸ `Static`**mkdir**(`name`: string, `user?`: [User](_entities_user_entity_.user.md), `directory?`: [Media](_entities_media_entity_.media.md) \| null): Promise<[Media](_entities_media_entity_.media.md)\>

*Defined in [lynx/entities/media.entity.ts:185](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L185)*

#### Parameters:

Name | Type |
------ | ------ |
`name` | string |
`user?` | [User](_entities_user_entity_.user.md) |
`directory?` | [Media](_entities_media_entity_.media.md) \| null |

**Returns:** Promise<[Media](_entities_media_entity_.media.md)\>

___

### persist

▸ `Static`**persist**(`uploadMedia`: File, `user`: [User](_entities_user_entity_.user.md), `directory?`: [Media](_entities_media_entity_.media.md)): Promise<[Media](_entities_media_entity_.media.md)\>

*Defined in [lynx/entities/media.entity.ts:129](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L129)*

Generate a new MediaEntity from an uploaded file using the Multer library

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`uploadMedia` | File | the multer File |
`user` | [User](_entities_user_entity_.user.md) | the user performing the request (aka the onwer of the file) |
`directory?` | [Media](_entities_media_entity_.media.md) | the (optional) virtual parent directory  |

**Returns:** Promise<[Media](_entities_media_entity_.media.md)\>

___

### persistTempFile

▸ `Static`**persistTempFile**(`originalName`: string, `path`: string, `user`: [User](_entities_user_entity_.user.md), `directory?`: [Media](_entities_media_entity_.media.md)): Promise<[Media](_entities_media_entity_.media.md)\>

*Defined in [lynx/entities/media.entity.ts:169](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/media.entity.ts#L169)*

Generate a new MediaEntity from a local temporary file

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`originalName` | string | the original name of the file |
`path` | string | the temporary path of the file |
`user` | [User](_entities_user_entity_.user.md) | the user perfrming the request (aka the owner of the file) |
`directory?` | [Media](_entities_media_entity_.media.md) | the (optional) virtual parent directory  |

**Returns:** Promise<[Media](_entities_media_entity_.media.md)\>

___

### preload

▸ `Static`**preload**<T\>(`this`: ObjectType<T\>, `entityLike`: DeepPartial<T\>): Promise<T \| undefined\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[preload](_entities_base_entity_.baseentity.md#preload)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:104*

Creates a new entity from the given plain javascript object. If entity already exist in the database, then
it loads it (and everything related to it), replaces all values with the new ones from the given object
and returns this new entity. This new entity is actually a loaded from the db entity with all properties
replaced from the new object.

Note that given entity-like object must have an entity id / primary key to find entity by.
Returns undefined if entity with given id was not found.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`entityLike` | DeepPartial<T\> |

**Returns:** Promise<T \| undefined\>

___

### query

▸ `Static`**query**<T\>(`this`: ObjectType<T\>, `query`: string, `parameters?`: any[]): Promise<any\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[query](_entities_base_entity_.baseentity.md#query)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:218*

Executes a raw SQL query and returns a raw database results.
Raw query execution is supported only by relational databases (MongoDB is not supported).

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`query` | string |
`parameters?` | any[] |

**Returns:** Promise<any\>

___

### remove

▸ `Static`**remove**<T\>(`this`: ObjectType<T\>, `entities`: T[], `options?`: RemoveOptions): Promise<T[]\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[remove](_entities_base_entity_.baseentity.md#remove)*

*Overrides [BaseEntity](_entities_base_entity_.baseentity.md).[remove](_entities_base_entity_.baseentity.md#remove)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:118*

Removes a given entities from the database.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`entities` | T[] |
`options?` | RemoveOptions |

**Returns:** Promise<T[]\>

___

### save

▸ `Static`**save**<T\>(`this`: ObjectType<T\>, `entities`: T[], `options?`: SaveOptions): Promise<T[]\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[save](_entities_base_entity_.baseentity.md#save)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:109*

Saves all given entities in the database.
If entities do not exist in the database then inserts, otherwise updates.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`entities` | T[] |
`options?` | SaveOptions |

**Returns:** Promise<T[]\>

▸ `Static`**save**<T\>(`this`: ObjectType<T\>, `entity`: T, `options?`: SaveOptions): Promise<T\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[save](_entities_base_entity_.baseentity.md#save)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:114*

Saves a given entity in the database.
If entity does not exist in the database then inserts, otherwise updates.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`entity` | T |
`options?` | SaveOptions |

**Returns:** Promise<T\>

___

### softRemove

▸ `Static`**softRemove**<T\>(`this`: ObjectType<T\>, `entities`: T[], `options?`: SaveOptions): Promise<T[]\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[softRemove](_entities_base_entity_.baseentity.md#softremove)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:126*

Records the delete date of all given entities.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`entities` | T[] |
`options?` | SaveOptions |

**Returns:** Promise<T[]\>

▸ `Static`**softRemove**<T\>(`this`: ObjectType<T\>, `entity`: T, `options?`: SaveOptions): Promise<T\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[softRemove](_entities_base_entity_.baseentity.md#softremove)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:130*

Records the delete date of a given entity.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`entity` | T |
`options?` | SaveOptions |

**Returns:** Promise<T\>

___

### update

▸ `Static`**update**<T\>(`this`: ObjectType<T\>, `criteria`: string \| string[] \| number \| number[] \| Date \| Date[] \| ObjectID \| ObjectID[] \| FindConditions<T\>, `partialEntity`: QueryDeepPartialEntity<T\>, `options?`: SaveOptions): Promise<UpdateResult\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[update](_entities_base_entity_.baseentity.md#update)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:144*

Updates entity partially. Entity can be found by a given conditions.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient UPDATE query.
Does not check if entity exist in the database.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`criteria` | string \| string[] \| number \| number[] \| Date \| Date[] \| ObjectID \| ObjectID[] \| FindConditions<T\> |
`partialEntity` | QueryDeepPartialEntity<T\> |
`options?` | SaveOptions |

**Returns:** Promise<UpdateResult\>

___

### useConnection

▸ `Static`**useConnection**(`connection`: Connection): void

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[useConnection](_entities_base_entity_.baseentity.md#useconnection)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:53*

Sets connection to be used by entity.

#### Parameters:

Name | Type |
------ | ------ |
`connection` | Connection |

**Returns:** void
