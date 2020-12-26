**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["entities/role.entity"](../modules/_entities_role_entity_.md) / Role

# Class: Role

## Hierarchy

* [BaseEntity](_entities_base_entity_.baseentity.md)

  ↳ **Role**

## Index

### Properties

* [createdAt](_entities_role_entity_.role.md#createdat)
* [description](_entities_role_entity_.role.md#description)
* [hiddenFields](_entities_role_entity_.role.md#hiddenfields)
* [id](_entities_role_entity_.role.md#id)
* [level](_entities_role_entity_.role.md#level)
* [name](_entities_role_entity_.role.md#name)
* [readableName](_entities_role_entity_.role.md#readablename)
* [updatedAt](_entities_role_entity_.role.md#updatedat)
* [users](_entities_role_entity_.role.md#users)
* [ADMIN](_entities_role_entity_.role.md#admin)
* [ADMIN\_LEVEL](_entities_role_entity_.role.md#admin_level)
* [STAFF](_entities_role_entity_.role.md#staff)
* [STAFF\_LEVEL](_entities_role_entity_.role.md#staff_level)
* [target](_entities_role_entity_.role.md#target)

### Methods

* [addHiddenField](_entities_role_entity_.role.md#addhiddenfield)
* [hasId](_entities_role_entity_.role.md#hasid)
* [recover](_entities_role_entity_.role.md#recover)
* [reload](_entities_role_entity_.role.md#reload)
* [remove](_entities_role_entity_.role.md#remove)
* [removeHiddenField](_entities_role_entity_.role.md#removehiddenfield)
* [save](_entities_role_entity_.role.md#save)
* [serialize](_entities_role_entity_.role.md#serialize)
* [softRemove](_entities_role_entity_.role.md#softremove)
* [clear](_entities_role_entity_.role.md#clear)
* [count](_entities_role_entity_.role.md#count)
* [create](_entities_role_entity_.role.md#create)
* [createQueryBuilder](_entities_role_entity_.role.md#createquerybuilder)
* [delete](_entities_role_entity_.role.md#delete)
* [find](_entities_role_entity_.role.md#find)
* [findAndCount](_entities_role_entity_.role.md#findandcount)
* [findByIds](_entities_role_entity_.role.md#findbyids)
* [findOne](_entities_role_entity_.role.md#findone)
* [findOneOrFail](_entities_role_entity_.role.md#findoneorfail)
* [getId](_entities_role_entity_.role.md#getid)
* [getRepository](_entities_role_entity_.role.md#getrepository)
* [hasId](_entities_role_entity_.role.md#hasid)
* [insert](_entities_role_entity_.role.md#insert)
* [merge](_entities_role_entity_.role.md#merge)
* [preload](_entities_role_entity_.role.md#preload)
* [query](_entities_role_entity_.role.md#query)
* [remove](_entities_role_entity_.role.md#remove)
* [save](_entities_role_entity_.role.md#save)
* [softRemove](_entities_role_entity_.role.md#softremove)
* [update](_entities_role_entity_.role.md#update)
* [useConnection](_entities_role_entity_.role.md#useconnection)

## Properties

### createdAt

•  **createdAt**: Date

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[createdAt](_entities_base_entity_.baseentity.md#createdat)*

*Defined in [lynx/entities/base.entity.ts:8](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/base.entity.ts#L8)*

___

### description

•  **description**: string

*Defined in [lynx/entities/role.entity.ts:22](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/role.entity.ts#L22)*

___

### hiddenFields

•  **hiddenFields**: string[] = []

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[hiddenFields](_entities_base_entity_.baseentity.md#hiddenfields)*

*Defined in [lynx/entities/base.entity.ts:11](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/base.entity.ts#L11)*

___

### id

•  **id**: number

*Defined in [lynx/entities/role.entity.ts:13](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/role.entity.ts#L13)*

___

### level

•  **level**: number

*Defined in [lynx/entities/role.entity.ts:25](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/role.entity.ts#L25)*

___

### name

•  **name**: string

*Defined in [lynx/entities/role.entity.ts:16](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/role.entity.ts#L16)*

___

### readableName

•  **readableName**: string

*Defined in [lynx/entities/role.entity.ts:19](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/role.entity.ts#L19)*

___

### updatedAt

•  **updatedAt**: Date

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[updatedAt](_entities_base_entity_.baseentity.md#updatedat)*

*Defined in [lynx/entities/base.entity.ts:9](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/base.entity.ts#L9)*

___

### users

•  **users**: [User](_entities_user_entity_.user.md)[]

*Defined in [lynx/entities/role.entity.ts:28](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/role.entity.ts#L28)*

___

### ADMIN

▪ `Static` `Readonly` **ADMIN**: \"admin\" = "admin"

*Defined in [lynx/entities/role.entity.ts:7](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/role.entity.ts#L7)*

___

### ADMIN\_LEVEL

▪ `Static` `Readonly` **ADMIN\_LEVEL**: 1000 = 1000

*Defined in [lynx/entities/role.entity.ts:8](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/role.entity.ts#L8)*

___

### STAFF

▪ `Static` `Readonly` **STAFF**: \"staff\" = "staff"

*Defined in [lynx/entities/role.entity.ts:9](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/role.entity.ts#L9)*

___

### STAFF\_LEVEL

▪ `Static` `Readonly` **STAFF\_LEVEL**: 500 = 500

*Defined in [lynx/entities/role.entity.ts:10](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/role.entity.ts#L10)*

___

### target

▪ `Static` `Readonly` **target**: Function \| string

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[target](_entities_base_entity_.baseentity.md#target)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:63*

Returns object that is managed by this repository.
If this repository manages entity from schema,
then it returns a name of that schema instead.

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

▸ **remove**(`options?`: RemoveOptions): Promise<this\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[remove](_entities_base_entity_.baseentity.md#remove)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:37*

Removes current entity from the database.

#### Parameters:

Name | Type |
------ | ------ |
`options?` | RemoveOptions |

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

▸ `Static`**remove**<T\>(`this`: ObjectType<T\>, `entity`: T, `options?`: RemoveOptions): Promise<T\>

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[remove](_entities_base_entity_.baseentity.md#remove)*

*Defined in node_modules/typeorm/repository/BaseEntity.d.ts:122*

Removes a given entity from the database.

#### Type parameters:

Name | Type |
------ | ------ |
`T` | BaseEntity |

#### Parameters:

Name | Type |
------ | ------ |
`this` | ObjectType<T\> |
`entity` | T |
`options?` | RemoveOptions |

**Returns:** Promise<T\>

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
