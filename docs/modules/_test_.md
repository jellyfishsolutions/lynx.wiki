**[lynx-framework](../README.md)**

> [Globals](../globals.md) / "test"

# Module: "test"

## Index

### Variables

* [app](_test_.md#app)
* [myConfig](_test_.md#myconfig)
* [port](_test_.md#port)

## Variables

### app

• `Const` **app**: [App](../classes/_app_.app.md) = new App(myConfig)

*Defined in [lynx/test.ts:7](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/test.ts#L7)*

___

### myConfig

• `Let` **myConfig**: [Config](../interfaces/_config_.config.md) = new ConfigBuilder(\_\_dirname).setDatabase("lynx\_cms").build()

*Defined in [lynx/test.ts:5](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/test.ts#L5)*

___

### port

• `Const` **port**: number = Number(process.env.PORT) \|\| 3000

*Defined in [lynx/test.ts:3](https://github.com/jellyfishsolutions/lynx/blob/0619833/lynx/test.ts#L3)*
