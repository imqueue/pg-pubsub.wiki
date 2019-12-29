[@imqueue/pg-pubsub - v1.1.3](../README) › [Globals](../globals.md) › [PgPubSub](pgpubsub.md)

# Class: PgPubSub

Implements LISTEN/NOTIFY client for PostgreSQL connections.

It is a basic public interface of this library, so the end-user is going
to work with this class directly to solve his/her tasks.

Importing:
~~~typescript
import { AnyJson, PgPubSub } from '@imqueue/pg-pubsub';
~~~

Instantiation:
~~~typescript
const pubSub = new PgPubSub(options)
~~~

**`see`** PgPubSubOptions

Connecting and listening:
~~~typescript
pubSub.on('connect', async () => {
    await pubSub.listen('ChannelOne');
    await pubSub.listen('ChannelTwo');
});
// or, even better:
pubSub.on('connect', async () => {
    await Promise.all(
        ['ChannelOne', 'ChannelTwo'].map(channel => channel.listen()),
    );
});
// or. less reliable:
await pubSub.connect();
await Promise.all(
    ['ChannelOne', 'ChannelTwo'].map(channel => channel.listen()),
);
~~~

Handle messages:
~~~typescript
pubSub.on('message', (channel: string, payload: AnyJson) =>
    console.log(channel, payload);
);
// or, using channels
pubSub.channels.on('ChannelOne', (payload: AnyJson) =>
    console.log(1, payload),
);
pubSub.channels.on('ChannelTwo', (payload: AnyJson) =>
    console.log(2, payload),
);
~~~

Destroying:
~~~typescript
await pubSub.destroy();
~~~

Closing and re-using connection:
~~~typescript
await pubSub.close();
await pubSub.connect();
~~~

This close/connect technique may be used when doing some heavy message
handling, so while you close, another running copy may handle next
messages...

## Hierarchy

* EventEmitter

  ↳ **PgPubSub**

## Index

### Constructors

* [constructor](pgpubsub#constructor)

### Properties

* [channels](pgpubsub#channels)
* [logger](pgpubsub#logger)
* [options](pgpubsub#options)
* [pgClient](pgpubsub#pgclient)
* [defaultMaxListeners](pgpubsub#static-defaultmaxlisteners)

### Methods

* [activeChannels](pgpubsub#activechannels)
* [addListener](pgpubsub#addlistener)
* [allChannels](pgpubsub#allchannels)
* [close](pgpubsub#close)
* [connect](pgpubsub#connect)
* [destroy](pgpubsub#destroy)
* [emit](pgpubsub#emit)
* [eventNames](pgpubsub#eventnames)
* [getMaxListeners](pgpubsub#getmaxlisteners)
* [inactiveChannels](pgpubsub#inactivechannels)
* [listen](pgpubsub#listen)
* [listenerCount](pgpubsub#listenercount)
* [listeners](pgpubsub#listeners)
* [notify](pgpubsub#notify)
* [off](pgpubsub#off)
* [on](pgpubsub#on)
* [once](pgpubsub#once)
* [prependListener](pgpubsub#prependlistener)
* [prependOnceListener](pgpubsub#prependoncelistener)
* [rawListeners](pgpubsub#rawlisteners)
* [removeAllListeners](pgpubsub#removealllisteners)
* [removeListener](pgpubsub#removelistener)
* [setMaxListeners](pgpubsub#setmaxlisteners)
* [unlisten](pgpubsub#unlisten)
* [unlistenAll](pgpubsub#unlistenall)
* [listenerCount](pgpubsub#static-listenercount)

## Constructors

###  constructor

\+ **new PgPubSub**(`options`: Partial‹[PgPubSubOptions](../pgpubsuboptions)›, `logger`: [AnyLogger](../anylogger.md)): *[PgPubSub](pgpubsub.md)*

*Defined in [src/PgPubSub.ts:128](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L128)*

**`constructor`** 

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`options` | Partial‹[PgPubSubOptions](../pgpubsuboptions)› | - | options |
`logger` | [AnyLogger](../anylogger) |  console | logger  |

**Returns:** *[PgPubSub](pgpubsub)*

## Properties

###  channels

• **channels**: *[PgChannelEmitter](pgchannelemitter)* =  new PgChannelEmitter()

*Defined in [src/PgPubSub.ts:125](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L125)*

___

###  logger

• **logger**: *[AnyLogger](../anylogger)*

*Defined in [src/PgPubSub.ts:137](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L137)*

logger

___

###  options

• **options**: *[PgPubSubOptions](../pgpubsuboptions)*

*Defined in [src/PgPubSub.ts:124](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L124)*

___

###  pgClient

• **pgClient**: *[PgClient](../pgclient)*

*Defined in [src/PgPubSub.ts:123](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L123)*

___

### `Static` defaultMaxListeners

▪ **defaultMaxListeners**: *number*

*Inherited from void*

Defined in node_modules/@types/node/events.d.ts:19

## Methods

###  activeChannels

▸ **activeChannels**(): *string[]*

*Defined in [src/PgPubSub.ts:262](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L262)*

Returns list of all active subscribed channels

**Returns:** *string[]*

___

###  addListener

▸ **addListener**(`event`: string | symbol, `listener`: function): *this*

*Inherited from void*

*Overrides void*

Defined in node_modules/@types/node/events.d.ts:21

**Parameters:**

▪ **event**: *string | symbol*

▪ **listener**: *function*

▸ (...`args`: any[]): *void*

**Parameters:**

Name | Type |
------ | ------ |
`...args` | any[] |

**Returns:** *this*

___

###  allChannels

▸ **allChannels**(): *string[]*

*Defined in [src/PgPubSub.ts:286](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L286)*

Returns list of all known channels, despite the fact they are listening
(active) or not (inactive).

**Returns:** *string[]*

___

###  close

▸ **close**(): *Promise‹void›*

*Defined in [src/PgPubSub.ts:172](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L172)*

Safely closes this database connection

**Returns:** *Promise‹void›*

___

###  connect

▸ **connect**(): *Promise‹void›*

*Defined in [src/PgPubSub.ts:157](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L157)*

Establishes re-connectable database connection

**Returns:** *Promise‹void›*

___

###  destroy

▸ **destroy**(): *Promise‹void›*

*Defined in [src/PgPubSub.ts:299](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L299)*

Destroys this object properly, destroying all locks,
closing all connections and removing all event listeners to avoid
memory leaking. So whenever you need to destroy an object
programmatically - use this method.
Note, that after destroy it is broken and should be removed from memory.

**Returns:** *Promise‹void›*

___

###  emit

▸ **emit**(`event`: string | symbol, ...`args`: any[]): *boolean*

*Inherited from void*

*Overrides void*

Defined in node_modules/@types/node/events.d.ts:33

**Parameters:**

Name | Type |
------ | ------ |
`event` | string &#124; symbol |
`...args` | any[] |

**Returns:** *boolean*

___

###  eventNames

▸ **eventNames**(): *Array‹string | symbol›*

*Inherited from void*

*Overrides void*

Defined in node_modules/@types/node/events.d.ts:34

**Returns:** *Array‹string | symbol›*

___

###  getMaxListeners

▸ **getMaxListeners**(): *number*

*Inherited from void*

*Overrides void*

Defined in node_modules/@types/node/events.d.ts:30

**Returns:** *number*

___

###  inactiveChannels

▸ **inactiveChannels**(): *string[]*

*Defined in [src/PgPubSub.ts:274](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L274)*

Returns list of all inactive channels (those which are known, but
not actively listening at a time)

**Returns:** *string[]*

___

###  listen

▸ **listen**(`channel`: string): *Promise‹void›*

*Defined in [src/PgPubSub.ts:187](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L187)*

Starts listening given channel. If singleListener option is set to
true, it guarantees that only one process would be able to listen
this channel at a time.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`channel` | string | channel name to listen |

**Returns:** *Promise‹void›*

___

###  listenerCount

▸ **listenerCount**(`type`: string | symbol): *number*

*Inherited from void*

*Overrides void*

Defined in node_modules/@types/node/events.d.ts:35

**Parameters:**

Name | Type |
------ | ------ |
`type` | string &#124; symbol |

**Returns:** *number*

___

###  listeners

▸ **listeners**(`event`: string | symbol): *Function[]*

*Inherited from void*

*Overrides void*

Defined in node_modules/@types/node/events.d.ts:31

**Parameters:**

Name | Type |
------ | ------ |
`event` | string &#124; symbol |

**Returns:** *Function[]*

___

###  notify

▸ **notify**(`channel`: string, `payload`: [AnyJson](../globals#anyjson)): *Promise‹void›*

*Defined in [src/PgPubSub.ts:251](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L251)*

Performs NOTIFY to a given chanel with a given payload to all
listening subscribers

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`channel` | string | channel to publish to |
`payload` | [AnyJson](../globals#anyjson) | payload to publish for subscribers |

**Returns:** *Promise‹void›*

___

###  off

▸ **off**(`event`: string | symbol, `listener`: function): *this*

*Inherited from void*

*Overrides void*

Defined in node_modules/@types/node/events.d.ts:27

**Parameters:**

▪ **event**: *string | symbol*

▪ **listener**: *function*

▸ (...`args`: any[]): *void*

**Parameters:**

Name | Type |
------ | ------ |
`...args` | any[] |

**Returns:** *this*

___

###  on

▸ **on**(`event`: "end" | "connect" | "close", `listener`: [VoidListener](../globals#voidlistener)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:41](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L41)*

**Parameters:**

Name | Type |
------ | ------ |
`event` | "end" &#124; "connect" &#124; "close" |
`listener` | [VoidListener](../globals#voidlistener) |

**Returns:** *this*

▸ **on**(`event`: "listen" | "unlisten", `listener`: [ChannelsListener](../globals#channelslistener)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:42](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L42)*

**Parameters:**

Name | Type |
------ | ------ |
`event` | "listen" &#124; "unlisten" |
`listener` | [ChannelsListener](../globals#channelslistener) |

**Returns:** *this*

▸ **on**(`event`: "error", `listener`: [ErrorListener](../globals#errorlistener)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:43](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L43)*

**Parameters:**

Name | Type |
------ | ------ |
`event` | "error" |
`listener` | [ErrorListener](../globals#errorlistener) |

**Returns:** *this*

▸ **on**(`event`: "reconnect", `listener`: [ReconnectListener](../globals#reconnectlistener)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:44](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L44)*

**Parameters:**

Name | Type |
------ | ------ |
`event` | "reconnect" |
`listener` | [ReconnectListener](../globals#reconnectlistener) |

**Returns:** *this*

▸ **on**(`event`: "message", `listener`: [MessageListener](../globals#messagelistener)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:45](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L45)*

**Parameters:**

Name | Type |
------ | ------ |
`event` | "message" |
`listener` | [MessageListener](../globals#messagelistener) |

**Returns:** *this*

▸ **on**(`event`: string | symbol, `listener`: [AnyListener](../globals#anylistener)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:46](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L46)*

**Parameters:**

Name | Type |
------ | ------ |
`event` | string &#124; symbol |
`listener` | [AnyListener](../globals#anylistener) |

**Returns:** *this*

___

###  once

▸ **once**(`event`: "end" | "connect" | "close", `listener`: [VoidListener](../globals#voidlistener)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:48](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L48)*

**Parameters:**

Name | Type |
------ | ------ |
`event` | "end" &#124; "connect" &#124; "close" |
`listener` | [VoidListener](../globals#voidlistener) |

**Returns:** *this*

▸ **once**(`event`: "listen" | "unlisten", `listener`: [ChannelsListener](../globals#channelslistener)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:49](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L49)*

**Parameters:**

Name | Type |
------ | ------ |
`event` | "listen" &#124; "unlisten" |
`listener` | [ChannelsListener](../globals#channelslistener) |

**Returns:** *this*

▸ **once**(`event`: "error", `listener`: [ErrorListener](../globals#errorlistener)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:50](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L50)*

**Parameters:**

Name | Type |
------ | ------ |
`event` | "error" |
`listener` | [ErrorListener](../globals#errorlistener) |

**Returns:** *this*

▸ **once**(`event`: "reconnect", `listener`: [ReconnectListener](../globals#reconnectlistener)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:51](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L51)*

**Parameters:**

Name | Type |
------ | ------ |
`event` | "reconnect" |
`listener` | [ReconnectListener](../globals#reconnectlistener) |

**Returns:** *this*

▸ **once**(`event`: "message", `listener`: [MessageListener](../globals#messagelistener)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:52](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L52)*

**Parameters:**

Name | Type |
------ | ------ |
`event` | "message" |
`listener` | [MessageListener](../globals#messagelistener) |

**Returns:** *this*

▸ **once**(`event`: string | symbol, `listener`: [AnyListener](../globals#anylistener)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:53](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L53)*

**Parameters:**

Name | Type |
------ | ------ |
`event` | string &#124; symbol |
`listener` | [AnyListener](../globals#anylistener) |

**Returns:** *this*

___

###  prependListener

▸ **prependListener**(`event`: string | symbol, `listener`: function): *this*

*Inherited from void*

*Overrides void*

Defined in node_modules/@types/node/events.d.ts:24

**Parameters:**

▪ **event**: *string | symbol*

▪ **listener**: *function*

▸ (...`args`: any[]): *void*

**Parameters:**

Name | Type |
------ | ------ |
`...args` | any[] |

**Returns:** *this*

___

###  prependOnceListener

▸ **prependOnceListener**(`event`: string | symbol, `listener`: function): *this*

*Inherited from void*

*Overrides void*

Defined in node_modules/@types/node/events.d.ts:25

**Parameters:**

▪ **event**: *string | symbol*

▪ **listener**: *function*

▸ (...`args`: any[]): *void*

**Parameters:**

Name | Type |
------ | ------ |
`...args` | any[] |

**Returns:** *this*

___

###  rawListeners

▸ **rawListeners**(`event`: string | symbol): *Function[]*

*Inherited from void*

*Overrides void*

Defined in node_modules/@types/node/events.d.ts:32

**Parameters:**

Name | Type |
------ | ------ |
`event` | string &#124; symbol |

**Returns:** *Function[]*

___

###  removeAllListeners

▸ **removeAllListeners**(`event?`: string | symbol): *this*

*Inherited from void*

*Overrides void*

Defined in node_modules/@types/node/events.d.ts:28

**Parameters:**

Name | Type |
------ | ------ |
`event?` | string &#124; symbol |

**Returns:** *this*

___

###  removeListener

▸ **removeListener**(`event`: string | symbol, `listener`: function): *this*

*Inherited from void*

*Overrides void*

Defined in node_modules/@types/node/events.d.ts:26

**Parameters:**

▪ **event**: *string | symbol*

▪ **listener**: *function*

▸ (...`args`: any[]): *void*

**Parameters:**

Name | Type |
------ | ------ |
`...args` | any[] |

**Returns:** *this*

___

###  setMaxListeners

▸ **setMaxListeners**(`n`: number): *this*

*Inherited from void*

*Overrides void*

Defined in node_modules/@types/node/events.d.ts:29

**Parameters:**

Name | Type |
------ | ------ |
`n` | number |

**Returns:** *this*

___

###  unlisten

▸ **unlisten**(`channel`: string): *Promise‹void›*

*Defined in [src/PgPubSub.ts:210](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L210)*

Stops listening of the given chanel, and, if singleListener option is
set to true - will release an acquired lock (if it was settled).

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`channel` | string | channel name to unlisten |

**Returns:** *Promise‹void›*

___

###  unlistenAll

▸ **unlistenAll**(): *Promise‹void›*

*Defined in [src/PgPubSub.ts:229](https://github.com/imqueue/pg-pubsub/blob/5a2e0bf/src/PgPubSub.ts#L229)*

Stops listening all connected channels, and, if singleListener option
is set to true - will release all acquired locks (if any was settled).

**Returns:** *Promise‹void›*

___

### `Static` listenerCount

▸ **listenerCount**(`emitter`: EventEmitter, `event`: string | symbol): *number*

*Inherited from void*

Defined in node_modules/@types/node/events.d.ts:18

**`deprecated`** since v4.0.0

**Parameters:**

Name | Type |
------ | ------ |
`emitter` | EventEmitter |
`event` | string &#124; symbol |

**Returns:** *number*
