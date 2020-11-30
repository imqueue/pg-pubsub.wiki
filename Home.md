> Globals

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

* [ACQUIRE\_INTERVAL](#acquire_interval)
* [DefaultOptions](#defaultoptions)
* [IS\_ONE\_PROCESS](#is_one_process)
* [RETRY\_DELAY](#retry_delay)
* [RETRY\_LIMIT](#retry_limit)
* [RX\_LOCK\_CHANNEL](#rx_lock_channel)
* [SCHEMA\_NAME](#schema_name)
* [SHUTDOWN\_TIMEOUT](#shutdown_timeout)
* [Timeout](#timeout)
* [timer](#timer)

### Functions

* [pack](#pack)
* [stringify](#stringify)
* [terminate](#terminate)
* [unpack](#unpack)

## Type aliases

### AnyJson

Ƭ  **AnyJson**: boolean \| number \| string \| null \| [JsonArray](#jsonarray) \| [JsonMap](JsonMap.md)

Represents any JSON-serializable value

___

### JsonArray

Ƭ  **JsonArray**: [AnyJson](#anyjson)[]

Represents JSON-serializable array

## Variables

### ACQUIRE\_INTERVAL

• `Const` **ACQUIRE\_INTERVAL**: 30000 = 30000

___

### DefaultOptions

• `Const` **DefaultOptions**: [PgPubSubOptions](PgPubSubOptions) = Object.freeze({ retryLimit: RETRY\_LIMIT, retryDelay: RETRY\_DELAY, singleListener: IS\_ONE\_PROCESS, acquireInterval: ACQUIRE\_INTERVAL, filtered: false,})

Hard-coded pre-set of PgPubSubOptions

**`see`** PgPubSubOptions

___

### IS\_ONE\_PROCESS

• `Const` **IS\_ONE\_PROCESS**: true = true

___

### RETRY\_DELAY

• `Const` **RETRY\_DELAY**: 100 = 100

___

### RETRY\_LIMIT

• `Const` **RETRY\_LIMIT**: number = Infinity

___

### RX\_LOCK\_CHANNEL

• `Const` **RX\_LOCK\_CHANNEL**: RegExp = new RegExp(\`^(\_\_${PgIpLock.name}\_\_:)+\`)

___

### SCHEMA\_NAME

• `Const` **SCHEMA\_NAME**: string = process.env.PG\_PUBSUB\_SCHEMA\_NAME \|\| 'pgip\_lock'

___

### SHUTDOWN\_TIMEOUT

• `Const` **SHUTDOWN\_TIMEOUT**: number = +( process.env.PG\_PUBSUB\_SHUTDOWN\_TIMEOUT \|\| 1000)

___

### Timeout

•  **Timeout**: any

___

### timer

• `Let` **timer**: any

## Functions

### pack

▸ **pack**(`input`: [AnyJson](#anyjson), `logger?`: [AnyLogger](AnyLogger.md), `pretty?`: boolean): string

Serializes given input object to JSON string. On error will return
serialized null value

#### Parameters:

Name | Type | Default value | Description |
------ | ------ | ------ | ------ |
`input` | [AnyJson](#anyjson) | - | serializable value |
`logger?` | [AnyLogger](AnyLogger) | - | - |
`pretty` | boolean | false | - |

**Returns:** string

___

### stringify

▸ **stringify**(`input`: [AnyJson](#anyjson), `pretty?`: undefined \| false \| true): string

Performs JSON.stringify on a given input taking into account
pretty flag.

**`access`** private

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`input` | [AnyJson](#anyjson) | serializable value |
`pretty?` | undefined \| false \| true | - |

**Returns:** string

___

### terminate

▸ **terminate**(): Promise\<void>

Performs graceful shutdown of running process releasing all instantiated
locks and properly destroy all their instances.

**Returns:** Promise\<void>

___

### unpack

▸ **unpack**(`input?`: undefined \| string, `logger?`: [AnyLogger](AnyLogger)): [AnyJson](globals.md#anyjson)

Deserializes given input JSON string to corresponding JSON value object.
On error will return empty object

#### Parameters:

Name | Type | Description |
------ | ------ | ------ |
`input?` | undefined \| string | string to deserialize |
`logger?` | [AnyLogger](AnyLogger) | - |

**Returns:** [AnyJson](#anyjson)
