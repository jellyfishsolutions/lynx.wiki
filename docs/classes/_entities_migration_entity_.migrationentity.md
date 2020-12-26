**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["entities/migration.entity"](../modules/_entities_migration_entity_.md) / MigrationEntity

# Class: MigrationEntity

## Hierarchy

* [BaseEntity](_entities_base_entity_.baseentity.md)

  ↳ **MigrationEntity**

## Index

### Constructors

* [constructor](_entities_migration_entity_.migrationentity.md#constructor)

### Properties

* [createdAt](_entities_migration_entity_.migrationentity.md#createdat)
* [hiddenFields](_entities_migration_entity_.migrationentity.md#hiddenfields)
* [id](_entities_migration_entity_.migrationentity.md#id)
* [name](_entities_migration_entity_.migrationentity.md#name)
* [status](_entities_migration_entity_.migrationentity.md#status)
* [updatedAt](_entities_migration_entity_.migrationentity.md#updatedat)
* [target](_entities_migration_entity_.migrationentity.md#target)

### Methods

* [addHiddenField](_entities_migration_entity_.migrationentity.md#addhiddenfield)
* [hasId](_entities_migration_entity_.migrationentity.md#hasid)
* [recover](_entities_migration_entity_.migrationentity.md#recover)
* [reload](_entities_migration_entity_.migrationentity.md#reload)
* [remove](_entities_migration_entity_.migrationentity.md#remove)
* [removeHiddenField](_entities_migration_entity_.migrationentity.md#removehiddenfield)
* [save](_entities_migration_entity_.migrationentity.md#save)
* [serialize](_entities_migration_entity_.migrationentity.md#serialize)
* [setExecuted](_entities_migration_entity_.migrationentity.md#setexecuted)
* [setFailed](_entities_migration_entity_.migrationentity.md#setfailed)
* [softRemove](_entities_migration_entity_.migrationentity.md#softremove)
* [wasExecuted](_entities_migration_entity_.migrationentity.md#wasexecuted)
* [clear](_entities_migration_entity_.migrationentity.md#clear)
* [count](_entities_migration_entity_.migrationentity.md#count)
* [create](_entities_migration_entity_.migrationentity.md#create)
* [createQueryBuilder](_entities_migration_entity_.migrationentity.md#createquerybuilder)
* [delete](_entities_migration_entity_.migrationentity.md#delete)
* [find](_entities_migration_entity_.migrationentity.md#find)
* [findAndCount](_entities_migration_entity_.migrationentity.md#findandcount)
* [findByIds](_entities_migration_entity_.migrationentity.md#findbyids)
* [findByName](_entities_migration_entity_.migrationentity.md#findbyname)
* [findOne](_entities_migration_entity_.migrationentity.md#findone)
* [findOneOrFail](_entities_migration_entity_.migrationentity.md#findoneorfail)
* [getId](_entities_migration_entity_.migrationentity.md#getid)
* [getRepository](_entities_migration_entity_.migrationentity.md#getrepository)
* [hasId](_entities_migration_entity_.migrationentity.md#hasid)
* [insert](_entities_migration_entity_.migrationentity.md#insert)
* [merge](_entities_migration_entity_.migrationentity.md#merge)
* [preload](_entities_migration_entity_.migrationentity.md#preload)
* [query](_entities_migration_entity_.migrationentity.md#query)
* [remove](_entities_migration_entity_.migrationentity.md#remove)
* [save](_entities_migration_entity_.migrationentity.md#save)
* [softRemove](_entities_migration_entity_.migrationentity.md#softremove)
* [update](_entities_migration_entity_.migrationentity.md#update)
* [useConnection](_entities_migration_entity_.migrationentity.md#useconnection)

## Constructors

### constructor

\+ **new MigrationEntity**(): [MigrationEntity](_entities_migration_entity_.migrationentity.md)

*Defined in [lynx/entities/migration.entity.ts:15](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/migration.entity.ts#L15)*

**Returns:** [MigrationEntity](_entities_migration_entity_.migrationentity.md)

## Properties

### createdAt

•  **createdAt**: Date

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[createdAt](_entities_base_entity_.baseentity.md#createdat)*

*Defined in [lynx/entities/base.entity.ts:8](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/base.entity.ts#L8)*

___

### hiddenFields

•  **hiddenFields**: string[] = []

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[hiddenFields](_entities_base_entity_.baseentity.md#hiddenfields)*

*Defined in [lynx/entities/base.entity.ts:11](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/base.entity.ts#L11)*

___

### id

•  **id**: number

*Defined in [lynx/entities/migration.entity.ts:12](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/migration.entity.ts#L12)*

___

### name

•  **name**: string

*Defined in [lynx/entities/migration.entity.ts:14](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/migration.entity.ts#L14)*

___

### status

•  **status**: [Status](../enums/_entities_migration_entity_.status.md)

*Defined in [lynx/entities/migration.entity.ts:15](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/migration.entity.ts#L15)*

___

### updatedAt

•  **updatedAt**: Date

*Inherited from [BaseEntity](_entities_base_entity_.baseentity.md).[updatedAt](_entities_base_entity_.baseentity.md#updatedat)*

*Defined in [lynx/entities/base.entity.ts:9](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/base.entity.ts#L9)*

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

### setExecuted

▸ **setExecuted**(): void

*Defined in [lynx/entities/migration.entity.ts:22](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/migration.entity.ts#L22)*

**Returns:** void

___

### setFailed

▸ **setFailed**(): void

*Defined in [lynx/entities/migration.entity.ts:25](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/migration.entity.ts#L25)*

**Returns:** void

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

### wasExecuted

▸ **wasExecuted**(): boolean

*Defined in [lynx/entities/migration.entity.ts:29](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/migration.entity.ts#L29)*

**Returns:** boolean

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

### findByName

▸ `Static`**findByName**(`name`: string): Promise<[MigrationEntity](_entities_migration_entity_.migrationentity.md) \| undefined\>

*Defined in [lynx/entities/migration.entity.ts:33](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/entities/migration.entity.ts#L33)*

#### Parameters:

Name | Type |
------ | ------ |
`name` | string |

**Returns:** Promise<[MigrationEntity](_entities_migration_entity_.migrationentity.md) \| undefined\>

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
