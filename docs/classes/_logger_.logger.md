**[lynx-framework](../README.md)**

> [Globals](../globals.md) / ["logger"](../modules/_logger_.md) / Logger

# Class: Logger

## Hierarchy

* **Logger**

## Index

### Constructors

* [constructor](_logger_.logger.md#constructor)

### Properties

* [level](_logger_.logger.md#level)
* [self](_logger_.logger.md#self)

### Accessors

* [head](_logger_.logger.md#head)
* [shared](_logger_.logger.md#shared)

### Methods

* [debug](_logger_.logger.md#debug)
* [error](_logger_.logger.md#error)
* [info](_logger_.logger.md#info)
* [log](_logger_.logger.md#log)
* [silly](_logger_.logger.md#silly)
* [verbose](_logger_.logger.md#verbose)
* [warn](_logger_.logger.md#warn)

## Constructors

### constructor

\+ `Private`**new Logger**(): [Logger](_logger_.logger.md)

*Defined in [lynx/logger.ts:21](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/logger.ts#L21)*

**Returns:** [Logger](_logger_.logger.md)

## Properties

### level

• `Private` **level**: [Level](../enums/_logger_.level.md) = Level.debug

*Defined in [lynx/logger.ts:25](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/logger.ts#L25)*

___

### self

▪ `Static` `Private` **self**: [Logger](_logger_.logger.md)

*Defined in [lynx/logger.ts:14](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/logger.ts#L14)*

## Accessors

### head

• `Private`get **head**(): string

*Defined in [lynx/logger.ts:27](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/logger.ts#L27)*

**Returns:** string

___

### shared

• `Static`get **shared**(): [Logger](_logger_.logger.md)

*Defined in [lynx/logger.ts:16](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/logger.ts#L16)*

**Returns:** [Logger](_logger_.logger.md)

## Methods

### debug

▸ **debug**(`msg`: any, ...`optionalParameters`: any[]): void

*Defined in [lynx/logger.ts:81](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/logger.ts#L81)*

#### Parameters:

Name | Type |
------ | ------ |
`msg` | any |
`...optionalParameters` | any[] |

**Returns:** void

___

### error

▸ **error**(`msg`: any, ...`optionalParameters`: any[]): void

*Defined in [lynx/logger.ts:37](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/logger.ts#L37)*

#### Parameters:

Name | Type |
------ | ------ |
`msg` | any |
`...optionalParameters` | any[] |

**Returns:** void

___

### info

▸ **info**(`msg`: any, ...`optionalParameters`: any[]): void

*Defined in [lynx/logger.ts:59](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/logger.ts#L59)*

#### Parameters:

Name | Type |
------ | ------ |
`msg` | any |
`...optionalParameters` | any[] |

**Returns:** void

___

### log

▸ **log**(`msg`: any, ...`optionalParameters`: any[]): void

*Defined in [lynx/logger.ts:33](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/logger.ts#L33)*

#### Parameters:

Name | Type |
------ | ------ |
`msg` | any |
`...optionalParameters` | any[] |

**Returns:** void

___

### silly

▸ **silly**(`msg`: any, ...`optionalParameters`: any[]): void

*Defined in [lynx/logger.ts:92](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/logger.ts#L92)*

#### Parameters:

Name | Type |
------ | ------ |
`msg` | any |
`...optionalParameters` | any[] |

**Returns:** void

___

### verbose

▸ **verbose**(`msg`: any, ...`optionalParameters`: any[]): void

*Defined in [lynx/logger.ts:70](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/logger.ts#L70)*

#### Parameters:

Name | Type |
------ | ------ |
`msg` | any |
`...optionalParameters` | any[] |

**Returns:** void

___

### warn

▸ **warn**(`msg`: any, ...`optionalParameters`: any[]): void

*Defined in [lynx/logger.ts:48](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/logger.ts#L48)*

#### Parameters:

Name | Type |
------ | ------ |
`msg` | any |
`...optionalParameters` | any[] |

**Returns:** void
