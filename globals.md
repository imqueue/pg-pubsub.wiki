[@imqueue/pg-pubsub - v1.1.3](README) › [Globals](globals.md)

# @imqueue/pg-pubsub - v1.1.3

## Index

### Classes

* [PgChannelEmitter](pgchannelemitter)
* [PgIpLock](pgiplock)
* [PgPubSub](pgpubsub)

### Interfaces

* [AnyLogger](anylogger)
* [JsonArray](jsonarray)
* [JsonMap](jsonmap)
* [PgClient](pgclient)
* [PgPubSubOptions](pgpubsuboptions)

### Type aliases

* [AnyJson](globals#anyjson)
* [AnyListener](globals#anylistener)
* [ChannelListener](globals#channellistener)
* [ChannelsListener](globals#channelslistener)
* [ErrorListener](globals#errorlistener)
* [MessageListener](globals#messagelistener)
* [ReconnectListener](globals#reconnectlistener)
* [VoidListener](globals#voidlistener)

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
* [printChannels](globals#printchannels)
* [terminate](globals#terminate)
* [unpack](globals#unpack)

### Object literals

* [DefaultOptions](globals#const-defaultoptions)

## Type aliases

###  AnyJson

Ƭ **AnyJson**: *boolean | number | string | null | [JsonArray](jsonarray) | [JsonMap](jsonmap.md)*

*Defined in [src/types/AnyJson.ts:19](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/types/AnyJson.ts#L19)*

Represents any JSON-serializable value

___

###  AnyListener

Ƭ **AnyListener**: *function*

*Defined in [src/types/Listeners.ts:67](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/types/Listeners.ts#L67)*

Any listener is untyped listener which may accept any number of arguments

**`param`** optional arguments, any number

#### Type declaration:

▸ (...`args`: any[]): *void*

**Parameters:**

Name | Type |
------ | ------ |
`...args` | any[] |

___

###  ChannelListener

Ƭ **ChannelListener**: *function*

*Defined in [src/types/Listeners.ts:60](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/types/Listeners.ts#L60)*

Channel event listener, where an event is a channel name, and payload
is accepted as an event data

**`param`** payload published to a channel

#### Type declaration:

▸ (`payload`: [AnyJson](globals#anyjson)): *void*

**Parameters:**

Name | Type |
------ | ------ |
`payload` | [AnyJson](globals#anyjson) |

___

###  ChannelsListener

Ƭ **ChannelsListener**: *function*

*Defined in [src/types/Listeners.ts:52](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/types/Listeners.ts#L52)*

Usually occurred within UNLISTEN calls or other cases, accepting list of
channel names it happened on

**`param`** list of  channel names

#### Type declaration:

▸ (`channels`: string[]): *void*

**Parameters:**

Name | Type |
------ | ------ |
`channels` | string[] |

___

###  ErrorListener

Ƭ **ErrorListener**: *function*

*Defined in [src/types/Listeners.ts:35](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/types/Listeners.ts#L35)*

Error listener, accepts any kind of Error as an argument

**`param`** error occurred with error event

#### Type declaration:

▸ (`err`: Error): *void*

**Parameters:**

Name | Type |
------ | ------ |
`err` | Error |

___

###  MessageListener

Ƭ **MessageListener**: *function*

*Defined in [src/types/Listeners.ts:44](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/types/Listeners.ts#L44)*

Notification message event listener, accepts channel and massage payload
as arguments

**`param`** channel name on which event occurred

**`param`** payload data coming from an event

#### Type declaration:

▸ (`channel`: string, `payload`: [AnyJson](globals#anyjson)): *void*

**Parameters:**

Name | Type |
------ | ------ |
`channel` | string |
`payload` | [AnyJson](globals#anyjson) |

___

###  ReconnectListener

Ƭ **ReconnectListener**: *function*

*Defined in [src/types/Listeners.ts:28](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/types/Listeners.ts#L28)*

Reconnection event listener, accepts retries number as an argument

**`param`** number of retries made before reconnect succeeds

#### Type declaration:

▸ (`retries`: number): *void*

**Parameters:**

Name | Type |
------ | ------ |
`retries` | number |

___

###  VoidListener

Ƭ **VoidListener**: *function*

*Defined in [src/types/Listeners.ts:21](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/types/Listeners.ts#L21)*

Listener with no arguments and no return values

#### Type declaration:

▸ (): *void*

## Variables

### `Const` ACQUIRE_INTERVAL

• **ACQUIRE_INTERVAL**: *30000* = 30000

*Defined in [src/constants.ts:21](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/constants.ts#L21)*

___

### `Const` IS_ONE_PROCESS

• **IS_ONE_PROCESS**: *true* = true

*Defined in [src/constants.ts:20](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/constants.ts#L20)*

___

### `Const` RETRY_DELAY

• **RETRY_DELAY**: *100* = 100

*Defined in [src/constants.ts:18](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/constants.ts#L18)*

___

### `Const` RETRY_LIMIT

• **RETRY_LIMIT**: *number* =  Infinity

*Defined in [src/constants.ts:19](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/constants.ts#L19)*

___

### `Const` RX_LOCK_CHANNEL

• **RX_LOCK_CHANNEL**: *RegExp* =  new RegExp(`^__${PgIpLock.name}__:`)

*Defined in [src/PgIpLock.ts:339](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgIpLock.ts#L339)*

___

### `Const` SCHEMA_NAME

• **SCHEMA_NAME**: *"pgip_lock"* = "pgip_lock"

*Defined in [src/constants.ts:16](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/constants.ts#L16)*

___

### `Const` SHUTDOWN_TIMEOUT

• **SHUTDOWN_TIMEOUT**: *500* = 500

*Defined in [src/constants.ts:17](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/constants.ts#L17)*

___

### `Let` timer

• **timer**: *any*

*Defined in [src/PgIpLock.ts:341](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgIpLock.ts#L341)*

## Functions

###  pack

▸ **pack**(`input`: [AnyJson](globals#anyjson), `logger?`: [AnyLogger](anylogger.md), `pretty`: boolean): *string*

*Defined in [src/helpers.ts:27](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/helpers.ts#L27)*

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

###  printChannels

▸ **printChannels**(`pubSub`: [PgPubSub](pgpubsub)): *void*

Defined in debug.ts:3

**Parameters:**

Name | Type |
------ | ------ |
`pubSub` | [PgPubSub](pgpubsub) |

**Returns:** *void*

___

###  terminate

▸ **terminate**(): *Promise‹void›*

*Defined in [src/PgIpLock.ts:346](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgIpLock.ts#L346)*

Performs graceful shutdown of running process releasing all instantiated
locks and properly destroy all their instances.

**Returns:** *Promise‹void›*

___

###  unpack

▸ **unpack**(`input?`: undefined | string, `logger?`: [AnyLogger](anylogger)): *[AnyJson](globals.md#anyjson)*

*Defined in [src/helpers.ts:57](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/helpers.ts#L57)*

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

*Defined in [src/types/PgPubSubOptions.ts:87](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/types/PgPubSubOptions.ts#L87)*

Hard-coded pre-set of PgPubSubOptions

**`see`** PgPubSubOptions

**`type`** {PgPubSubOptions}

###  acquireInterval

• **acquireInterval**: *number* =  ACQUIRE_INTERVAL

*Defined in [src/types/PgPubSubOptions.ts:91](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/types/PgPubSubOptions.ts#L91)*

###  retryDelay

• **retryDelay**: *number* =  RETRY_DELAY

*Defined in [src/types/PgPubSubOptions.ts:89](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/types/PgPubSubOptions.ts#L89)*

###  retryLimit

• **retryLimit**: *number* =  RETRY_LIMIT

*Defined in [src/types/PgPubSubOptions.ts:88](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/types/PgPubSubOptions.ts#L88)*

###  singleListener

• **singleListener**: *true* =  IS_ONE_PROCESS

*Defined in [src/types/PgPubSubOptions.ts:90](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/types/PgPubSubOptions.ts#L90)*
