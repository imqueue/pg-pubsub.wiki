# @imqueue/pg-pubsub - v1.2.5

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
* [PgPubSubOptions](pgpubsuboptions)

### Type aliases

* [AnyJson](globals#anyjson)

### Variables

* [ACQUIRE_INTERVAL](globals#const-acquire_interval)
* [IS_ONE_PROCESS](globals#const-is_one_process)
* [RETRY_DELAY](globals#const-retry_delay)
* [RETRY_LIMIT](globals#const-retry_limit)
* [RX_LOCK_CHANNEL](globals#const-rx_lock_channel)
* [SCHEMA_NAME](globals#const-schema_name)
* [SHUTDOWN_TIMEOUT](globals#const-shutdown_timeout)
* [timer](globals#let-timer)

### Functions

* [pack](globals#pack)
* [terminate](globals#terminate)
* [unpack](globals#unpack)

### Object literals

* [DefaultOptions](globals#const-defaultoptions)

## Type aliases

###  AnyJson

Ƭ **AnyJson**: *boolean | number | string | null | [JsonArray](jsonarray) | [JsonMap](jsonmap.md)*

*Defined in [src/types/AnyJson.ts:19](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/types/AnyJson.ts#L19)*

Represents any JSON-serializable value

## Variables

### `Const` ACQUIRE_INTERVAL

• **ACQUIRE_INTERVAL**: *30000* = 30000

*Defined in [src/constants.ts:21](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/constants.ts#L21)*

___

### `Const` IS_ONE_PROCESS

• **IS_ONE_PROCESS**: *true* = true

*Defined in [src/constants.ts:20](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/constants.ts#L20)*

___

### `Const` RETRY_DELAY

• **RETRY_DELAY**: *100* = 100

*Defined in [src/constants.ts:18](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/constants.ts#L18)*

___

### `Const` RETRY_LIMIT

• **RETRY_LIMIT**: *number* =  Infinity

*Defined in [src/constants.ts:19](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/constants.ts#L19)*

___

### `Const` RX_LOCK_CHANNEL

• **RX_LOCK_CHANNEL**: *RegExp* =  new RegExp(`^__${PgIpLock.name}__:`)

*Defined in [src/PgIpLock.ts:342](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgIpLock.ts#L342)*

___

### `Const` SCHEMA_NAME

• **SCHEMA_NAME**: *"pgip_lock"* = "pgip_lock"

*Defined in [src/constants.ts:16](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/constants.ts#L16)*

___

### `Const` SHUTDOWN_TIMEOUT

• **SHUTDOWN_TIMEOUT**: *500* = 500

*Defined in [src/constants.ts:17](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/constants.ts#L17)*

___

### `Let` timer

• **timer**: *any*

*Defined in [src/PgIpLock.ts:344](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgIpLock.ts#L344)*

## Functions

###  pack

▸ **pack**(`input`: [AnyJson](globals#anyjson), `logger?`: [AnyLogger](anylogger.md), `pretty`: boolean): *string*

*Defined in [src/helpers.ts:27](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/helpers.ts#L27)*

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

*Defined in [src/PgIpLock.ts:349](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgIpLock.ts#L349)*

Performs graceful shutdown of running process releasing all instantiated
locks and properly destroy all their instances.

**Returns:** *Promise‹void›*

___

###  unpack

▸ **unpack**(`input?`: undefined | string, `logger?`: [AnyLogger](anylogger)): *[AnyJson](globals.md#anyjson)*

*Defined in [src/helpers.ts:57](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/helpers.ts#L57)*

Deserializes given input JSON string to corresponding JSON value object.
On error will return empty object

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`input?` | undefined &#124; string | string to deserialize |
`logger?` | [AnyLogger](anylogger) | - |

**Returns:** *[AnyJson](globals#anyjson)*

## Object literals

### `Const` DefaultOptions

### ▪ **DefaultOptions**: *object*

*Defined in [src/types/PgPubSubOptions.ts:87](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/types/PgPubSubOptions.ts#L87)*

Hard-coded pre-set of PgPubSubOptions

**`see`** PgPubSubOptions

**`type`** {PgPubSubOptions}

###  acquireInterval

• **acquireInterval**: *number* =  ACQUIRE_INTERVAL

*Defined in [src/types/PgPubSubOptions.ts:91](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/types/PgPubSubOptions.ts#L91)*

###  retryDelay

• **retryDelay**: *number* =  RETRY_DELAY

*Defined in [src/types/PgPubSubOptions.ts:89](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/types/PgPubSubOptions.ts#L89)*

###  retryLimit

• **retryLimit**: *number* =  RETRY_LIMIT

*Defined in [src/types/PgPubSubOptions.ts:88](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/types/PgPubSubOptions.ts#L88)*

###  singleListener

• **singleListener**: *true* =  IS_ONE_PROCESS

*Defined in [src/types/PgPubSubOptions.ts:90](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/types/PgPubSubOptions.ts#L90)*
