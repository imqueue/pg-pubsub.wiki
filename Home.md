# single-listener - v1.0.0

## Index

### Classes

* [NoLock](nolock)
* [PgChannelEmitter](pgchannelemitter)
* [PgIpLock](pgiplock)
* [PgPubSub](pgpubsub)

### Interfaces

* [AnyLock](anylock)
* [AnyLogger](anylogger)
* [JsonArray](jsonarray)
* [JsonMap](jsonmap)
* [PgClient](pgclient)
* [PgIpLockOptions](pgiplockoptions)
* [PgPubSubOptions](pgpubsuboptions)

### Type aliases

* [AnyJson](globals#anyjson)

### Variables

* [ACQUIRE_INTERVAL](globals#const-acquire_interval)
* [CHANNEL](globals#const-channel)
* [DefaultOptions](globals#const-defaultoptions)
* [IS_ONE_PROCESS](globals#const-is_one_process)
* [RETRY_DELAY](globals#const-retry_delay)
* [RETRY_LIMIT](globals#const-retry_limit)
* [RX_LOCK_CHANNEL](globals#const-rx_lock_channel)
* [SCHEMA_NAME](globals#const-schema_name)
* [SHUTDOWN_TIMEOUT](globals#const-shutdown_timeout)
* [pubSub](globals#const-pubsub)
* [timer](globals#let-timer)

### Functions

* [pack](globals#pack)
* [terminate](globals#terminate)
* [unpack](globals#unpack)

## Type aliases

###  AnyJson

Ƭ **AnyJson**: *boolean | number | string | null | [JsonArray](jsonarray) | [JsonMap](jsonmap.md)*

*Defined in [src/types/AnyJson.ts:19](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/AnyJson.ts#L19)*

Represents any JSON-serializable value

## Variables

### `Const` ACQUIRE_INTERVAL

• **ACQUIRE_INTERVAL**: *30000* = 30000

*Defined in [src/constants.ts:21](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/constants.ts#L21)*

___

### `Const` CHANNEL

• **CHANNEL**: *"HelloChannel"* = "HelloChannel"

*Defined in [examples/single-listener/start.ts:20](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/examples/single-listener/start.ts#L20)*

___

### `Const` DefaultOptions

• **DefaultOptions**: *[PgPubSubOptions](pgpubsuboptions)* =  Object.freeze({
    retryLimit: RETRY_LIMIT,
    retryDelay: RETRY_DELAY,
    singleListener: IS_ONE_PROCESS,
    acquireInterval: ACQUIRE_INTERVAL,
    filtered: false,
})

*Defined in [src/types/PgPubSubOptions.ts:96](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/PgPubSubOptions.ts#L96)*

Hard-coded pre-set of PgPubSubOptions

**`see`** PgPubSubOptions

**`type`** {PgPubSubOptions}

___

### `Const` IS_ONE_PROCESS

• **IS_ONE_PROCESS**: *true* = true

*Defined in [src/constants.ts:20](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/constants.ts#L20)*

___

### `Const` RETRY_DELAY

• **RETRY_DELAY**: *100* = 100

*Defined in [src/constants.ts:18](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/constants.ts#L18)*

___

### `Const` RETRY_LIMIT

• **RETRY_LIMIT**: *number* =  Infinity

*Defined in [src/constants.ts:19](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/constants.ts#L19)*

___

### `Const` RX_LOCK_CHANNEL

• **RX_LOCK_CHANNEL**: *RegExp* =  new RegExp(`^__${PgIpLock.name}__:`)

*Defined in [src/PgIpLock.ts:342](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/PgIpLock.ts#L342)*

___

### `Const` SCHEMA_NAME

• **SCHEMA_NAME**: *"pgip_lock"* = "pgip_lock"

*Defined in [src/constants.ts:16](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/constants.ts#L16)*

___

### `Const` SHUTDOWN_TIMEOUT

• **SHUTDOWN_TIMEOUT**: *500* = 500

*Defined in [src/constants.ts:17](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/constants.ts#L17)*

___

### `Const` pubSub

• **pubSub**: *PgPubSub‹›* =  new PgPubSub({
    connectionString: 'postgres://postgres@localhost:5432/postgres',
    singleListener: true,
})

*Defined in [examples/single-listener/start.ts:21](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/examples/single-listener/start.ts#L21)*

___

### `Let` timer

• **timer**: *any*

*Defined in [examples/single-listener/start.ts:19](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/examples/single-listener/start.ts#L19)*

*Defined in [src/PgIpLock.ts:344](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/PgIpLock.ts#L344)*

## Functions

###  pack

▸ **pack**(`input`: [AnyJson](globals#anyjson), `logger?`: [AnyLogger](anylogger.md), `pretty`: boolean): *string*

*Defined in [src/helpers.ts:27](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/helpers.ts#L27)*

Serializes given input object to JSON string. On error will return
serialized null value

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`input` | [AnyJson](globals#anyjson) | - | serializable object |
`logger?` | [AnyLogger](anylogger) | - | - |
`pretty` | boolean | false | - |

**Returns:** *string*

___

###  terminate

▸ **terminate**(): *Promise‹void›*

*Defined in [src/PgIpLock.ts:349](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/PgIpLock.ts#L349)*

Performs graceful shutdown of running process releasing all instantiated
locks and properly destroy all their instances.

**Returns:** *Promise‹void›*

___

###  unpack

▸ **unpack**(`input?`: undefined | string, `logger?`: [AnyLogger](anylogger)): *[AnyJson](globals.md#anyjson)*

*Defined in [src/helpers.ts:57](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/helpers.ts#L57)*

Deserializes given input JSON string to corresponding JSON value object.
On error will return empty object

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`input?` | undefined &#124; string | string to deserialize |
`logger?` | [AnyLogger](anylogger) | - |

**Returns:** *[AnyJson](globals#anyjson)*
