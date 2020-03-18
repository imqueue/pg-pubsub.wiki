# @imqueue/pg-pubsub

## Index

### Classes

* [NoLock](NoLock)
* [PgChannelEmitter](PgChannelEmitter)
* [PgIpLock](PgIpLock)
* [PgPubSub](PgPubSub)

### Interfaces

* [AnyLock](AnyLock)
* [AnyLogger](AnyLogger)
* [JsonMap](JsonMap)
* [PgClient](PgClient)
* [PgIpLockOptions](PgIpLockOptions)
* [PgPubSubOptions](PgPubSubOptions)

### Type aliases

* [AnyJson](#anyjson)
* [JsonArray](#jsonarray)

### Variables

* [ACQUIRE_INTERVAL](#const-acquire_interval)
* [DefaultOptions](#const-defaultoptions)
* [IS_ONE_PROCESS](#const-is_one_process)
* [RETRY_DELAY](#const-retry_delay)
* [RETRY_LIMIT](#const-retry_limit)
* [RX_LOCK_CHANNEL](#const-rx_lock_channel)
* [SCHEMA_NAME](#const-schema_name)
* [SHUTDOWN_TIMEOUT](#const-shutdown_timeout)
* [Timeout](#timeout)
* [timer](#let-timer)

### Functions

* [pack](#pack)
* [stringify](#stringify)
* [terminate](#terminate)
* [unpack](#unpack)

## Type aliases

###  AnyJson

Ƭ **AnyJson**: *boolean | number | string | null | [JsonArray](#jsonarray) | [JsonMap](JsonMap.md)*

Represents any JSON-serializable value

___

###  JsonArray

Ƭ **JsonArray**: *[AnyJson](#anyjson)[]*

Represents JSON-serializable array

## Variables

### `Const` ACQUIRE_INTERVAL

• **ACQUIRE_INTERVAL**: *30000* = 30000

___

### `Const` DefaultOptions

• **DefaultOptions**: *[PgPubSubOptions](PgPubSubOptions)* = Object.freeze({
    retryLimit: RETRY_LIMIT,
    retryDelay: RETRY_DELAY,
    singleListener: IS_ONE_PROCESS,
    acquireInterval: ACQUIRE_INTERVAL,
    filtered: false,
})

Hard-coded pre-set of PgPubSubOptions

**`see`** PgPubSubOptions

___

### `Const` IS_ONE_PROCESS

• **IS_ONE_PROCESS**: *true* = true

___

### `Const` RETRY_DELAY

• **RETRY_DELAY**: *100* = 100

___

### `Const` RETRY_LIMIT

• **RETRY_LIMIT**: *number* = Infinity

___

### `Const` RX_LOCK_CHANNEL

• **RX_LOCK_CHANNEL**: *RegExp‹›* = new RegExp(`^__${PgIpLock.name}__:`)

___

### `Const` SCHEMA_NAME

• **SCHEMA_NAME**: *"pgip_lock"* = "pgip_lock"

___

### `Const` SHUTDOWN_TIMEOUT

• **SHUTDOWN_TIMEOUT**: *500* = 500

___

###  Timeout

• **Timeout**: *any*

___

### `Let` timer

• **timer**: *any*

## Functions

###  pack

▸ **pack**(`input`: [AnyJson](#anyjson), `logger?`: [AnyLogger](AnyLogger.md), `pretty`: boolean): *string*

Serializes given input object to JSON string. On error will return
serialized null value

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`input` | [AnyJson](#anyjson) | - | serializable value |
`logger?` | [AnyLogger](AnyLogger) | - | - |
`pretty` | boolean | false | - |

**Returns:** *string*

___

###  stringify

▸ **stringify**(`input`: [AnyJson](#anyjson), `pretty?`: undefined | false | true): *string*

Performs JSON.stringify on a given input taking into account
pretty flag.

**`access`** private

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`input` | [AnyJson](#anyjson) | serializable value |
`pretty?` | undefined &#124; false &#124; true | - |

**Returns:** *string*

___

###  terminate

▸ **terminate**(): *Promise‹void›*

Performs graceful shutdown of running process releasing all instantiated
locks and properly destroy all their instances.

**Returns:** *Promise‹void›*

___

###  unpack

▸ **unpack**(`input?`: undefined | string, `logger?`: [AnyLogger](AnyLogger)): *[AnyJson](globals.md#anyjson)*

Deserializes given input JSON string to corresponding JSON value object.
On error will return empty object

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`input?` | undefined &#124; string | string to deserialize |
`logger?` | [AnyLogger](AnyLogger) | - |

**Returns:** *[AnyJson](#anyjson)*
