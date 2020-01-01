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

### Events

* [close](pgpubsub#close)
* [connect](pgpubsub#connect)
* [end](pgpubsub#end)
* [error](pgpubsub#error)
* [listen](pgpubsub#listen)
* [message](pgpubsub#message)
* [notify](pgpubsub#notify)
* [reconnect](pgpubsub#reconnect)
* [unlisten](pgpubsub#unlisten)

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
* [isActive](pgpubsub#isactive)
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

*Defined in [src/PgPubSub.ts:299](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L299)*

**`constructor`** 

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`options` | Partial‹[PgPubSubOptions](../pgpubsuboptions)› | - | options |
`logger` | [AnyLogger](../anylogger) |  console | logger  |

**Returns:** *[PgPubSub](pgpubsub)*

## Events

###  close

• **close**(): *void*

*Defined in [src/types/events.ts:54](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/types/events.ts#L54)*

`'close'` event, occurs each time connection closed. Differs from `'end'`
event, because `'end'` event may occur many times during re-connectable
connection process, but `'close'` event states that connection was
safely programmatically closed and further re-connections won't happen.

**`asmemberof`** PgPubSub

**Returns:** *void*

___

###  connect

• **connect**(): *void*

*Defined in [src/types/events.ts:43](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/types/events.ts#L43)*

`'connect'` event, occurs each time database connection is established.

**`asmemberof`** PgPubSub

**Returns:** *void*

___

###  end

• **end**(): *void*

*Defined in [src/types/events.ts:35](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/types/events.ts#L35)*

`'end'` event, occurs whenever pg connection ends, so, literally it's simply
proxy to `'end'` event from `pg.Client`

**`asmemberof`** PgPubSub

**Returns:** *void*

___

###  error

• **error**(`err`: Error): *void*

*Defined in [src/types/events.ts:81](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/types/events.ts#L81)*

`'error'` event occurs each time connection error is happened

**`asmemberof`** PgPubSub

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`err` | Error | error occured during connection  |

**Returns:** *void*

___

###  listen

• **listen**(`channels`: string[]): *void*

*Defined in [src/types/events.ts:63](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/types/events.ts#L63)*

`'listen'` event occurs each time channel starts being listening

**`asmemberof`** PgPubSub

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`channels` | string[] | list of channels being started listening  |

**Returns:** *void*

___

###  message

• **message**(`channel`: string, `payload`: [AnyJson](../globals#anyjson)): *void*

*Defined in [src/types/events.ts:104](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/types/events.ts#L104)*

`'message'` event occurs each time database connection gets notification
to any listening channel. Fired before channel event emitted.

**`asmemberof`** PgPubSub

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`channel` | string | channel to which notification corresponding to |
`payload` | [AnyJson](../globals#anyjson) | notification message payload  |

**Returns:** *void*

___

###  notify

• **notify**(`channel`: string, `payload`: [AnyJson](../globals#anyjson)): *void*

*Defined in [src/types/events.ts:115](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/types/events.ts#L115)*

`'notify'` event occurs each time new message has been published to a
particular channel. Occurs right after database NOTIFY command succeeded.

**`asmemberof`** PgPubSub

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`channel` | string | channel to which notification was sent |
`payload` | [AnyJson](../globals#anyjson) | notification message payload  |

**Returns:** *void*

___

###  reconnect

• **reconnect**(`retries`: number): *void*

*Defined in [src/types/events.ts:93](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/types/events.ts#L93)*

`'reconnect'` event occurs each time, when the connection is successfully
established after connection retry. It is followed by a corresponding
`'connect'` event, but after all possible channel locks finished their
attempts to be re-acquired.

**`asmemberof`** PgPubSub

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`retries` | number | number of retries made before re-connect succeeded  |

**Returns:** *void*

___

###  unlisten

• **unlisten**(`channels`: string[]): *void*

*Defined in [src/types/events.ts:72](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/types/events.ts#L72)*

`'unlisten'` event occurs each time channel ends being listening

**`asmemberof`** PgPubSub

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`channels` | string[] | list of channels being stopped listening  |

**Returns:** *void*

## Properties

###  channels

• **channels**: *[PgChannelEmitter](pgchannelemitter)* =  new PgChannelEmitter()

*Defined in [src/PgPubSub.ts:296](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L296)*

___

###  logger

• **logger**: *[AnyLogger](../anylogger)*

*Defined in [src/PgPubSub.ts:308](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L308)*

logger

___

###  options

• **options**: *[PgPubSubOptions](../pgpubsuboptions)*

*Defined in [src/PgPubSub.ts:295](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L295)*

___

###  pgClient

• **pgClient**: *[PgClient](../pgclient)*

*Defined in [src/PgPubSub.ts:294](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L294)*

___

### `Static` defaultMaxListeners

▪ **defaultMaxListeners**: *number*

*Inherited from void*

Defined in node_modules/@types/node/events.d.ts:19

## Methods

###  activeChannels

▸ **activeChannels**(): *string[]*

*Defined in [src/PgPubSub.ts:424](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L424)*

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

*Defined in [src/PgPubSub.ts:448](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L448)*

Returns list of all known channels, despite the fact they are listening
(active) or not (inactive).

**Returns:** *string[]*

___

###  close

▸ **close**(): *Promise‹void›*

*Defined in [src/PgPubSub.ts:346](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L346)*

Safely closes this database connection

**Returns:** *Promise‹void›*

___

###  connect

▸ **connect**(): *Promise‹void›*

*Defined in [src/PgPubSub.ts:331](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L331)*

Establishes re-connectable database connection

**Returns:** *Promise‹void›*

___

###  destroy

▸ **destroy**(): *Promise‹void›*

*Defined in [src/PgPubSub.ts:478](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L478)*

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

*Defined in [src/PgPubSub.ts:436](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L436)*

Returns list of all inactive channels (those which are known, but
not actively listening at a time)

**Returns:** *string[]*

___

###  isActive

▸ **isActive**(`channel?`: undefined | string): *boolean*

*Defined in [src/PgPubSub.ts:461](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L461)*

If channel argument passed will return true if channel is in active
state (listening by this pub/sub), false - otherwise. If channel is
not specified - will return true if there is at least one active channel
listened by this pub/sub, false - otherwise.

**Parameters:**

Name | Type |
------ | ------ |
`channel?` | undefined &#124; string |

**Returns:** *boolean*

___

###  listen

▸ **listen**(`channel`: string): *Promise‹void›*

*Defined in [src/PgPubSub.ts:362](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L362)*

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

*Defined in [src/PgPubSub.ts:411](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L411)*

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

▸ **on**(`event`: "end", `listener`: [end](pgpubsub#end)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:54](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L54)*

Sets `'end'` event handler

**Parameters:**

Name | Type |
------ | ------ |
`event` | "end" |
`listener` | [end](pgpubsub#end) |

**Returns:** *this*

▸ **on**(`event`: "connect", `listener`: [connect](pgpubsub#connect)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:63](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L63)*

Sets `'connect'` event handler

**Parameters:**

Name | Type |
------ | ------ |
`event` | "connect" |
`listener` | [connect](pgpubsub#connect) |

**Returns:** *this*

▸ **on**(`event`: "close", `listener`: [close](pgpubsub#close)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:72](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L72)*

Sets `'close'` event handler

**Parameters:**

Name | Type |
------ | ------ |
`event` | "close" |
`listener` | [close](pgpubsub#close) |

**Returns:** *this*

▸ **on**(`event`: "listen", `listener`: [listen](pgpubsub#listen)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:81](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L81)*

Sets `'listen'` event handler

**Parameters:**

Name | Type |
------ | ------ |
`event` | "listen" |
`listener` | [listen](pgpubsub#listen) |

**Returns:** *this*

▸ **on**(`event`: "unlisten", `listener`: [unlisten](pgpubsub#unlisten)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:90](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L90)*

Sets `'unlisten'` event handler

**Parameters:**

Name | Type |
------ | ------ |
`event` | "unlisten" |
`listener` | [unlisten](pgpubsub#unlisten) |

**Returns:** *this*

▸ **on**(`event`: "error", `listener`: [error](pgpubsub#error)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:99](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L99)*

Sets `'error'` event handler

**Parameters:**

Name | Type |
------ | ------ |
`event` | "error" |
`listener` | [error](pgpubsub#error) |

**Returns:** *this*

▸ **on**(`event`: "reconnect", `listener`: [reconnect](pgpubsub#reconnect)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:108](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L108)*

Sets `'reconnect'` event handler

**Parameters:**

Name | Type |
------ | ------ |
`event` | "reconnect" |
`listener` | [reconnect](pgpubsub#reconnect) |

**Returns:** *this*

▸ **on**(`event`: "message", `listener`: [message](pgpubsub#message)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:117](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L117)*

Sets `'message'` event handler

**Parameters:**

Name | Type |
------ | ------ |
`event` | "message" |
`listener` | [message](pgpubsub#message) |

**Returns:** *this*

▸ **on**(`event`: "notify", `listener`: [notify](pgpubsub#notify)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:126](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L126)*

Sets `'notify'` event handler

**Parameters:**

Name | Type |
------ | ------ |
`event` | "notify" |
`listener` | [notify](pgpubsub#notify) |

**Returns:** *this*

▸ **on**(`event`: string | symbol, `listener`: function): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:134](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L134)*

Sets any unknown or user-defined event handler

**Parameters:**

▪ **event**: *string | symbol*

event name

▪ **listener**: *function*

event handler

▸ (...`args`: any[]): *void*

**Parameters:**

Name | Type |
------ | ------ |
`...args` | any[] |

**Returns:** *this*

___

###  once

▸ **once**(`event`: "end", `listener`: [end](pgpubsub#end)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:143](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L143)*

Sets `'end'` event handler, which fired only one single time

**Parameters:**

Name | Type |
------ | ------ |
`event` | "end" |
`listener` | [end](pgpubsub#end) |

**Returns:** *this*

▸ **once**(`event`: "connect", `listener`: [connect](pgpubsub#connect)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:152](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L152)*

Sets `'connect'` event handler, which fired only one single time

**Parameters:**

Name | Type |
------ | ------ |
`event` | "connect" |
`listener` | [connect](pgpubsub#connect) |

**Returns:** *this*

▸ **once**(`event`: "close", `listener`: [close](pgpubsub#close)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:161](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L161)*

Sets `'close'` event handler, which fired only one single time

**Parameters:**

Name | Type |
------ | ------ |
`event` | "close" |
`listener` | [close](pgpubsub#close) |

**Returns:** *this*

▸ **once**(`event`: "listen", `listener`: [listen](pgpubsub#listen)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:170](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L170)*

Sets `'listen'` event handler, which fired only one single time

**Parameters:**

Name | Type |
------ | ------ |
`event` | "listen" |
`listener` | [listen](pgpubsub#listen) |

**Returns:** *this*

▸ **once**(`event`: "unlisten", `listener`: [unlisten](pgpubsub#unlisten)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:179](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L179)*

Sets `'unlisten'` event handler, which fired only one single time

**Parameters:**

Name | Type |
------ | ------ |
`event` | "unlisten" |
`listener` | [unlisten](pgpubsub#unlisten) |

**Returns:** *this*

▸ **once**(`event`: "error", `listener`: [error](pgpubsub#error)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:188](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L188)*

Sets `'error'` event handler, which fired only one single time

**Parameters:**

Name | Type |
------ | ------ |
`event` | "error" |
`listener` | [error](pgpubsub#error) |

**Returns:** *this*

▸ **once**(`event`: "reconnect", `listener`: [reconnect](pgpubsub#reconnect)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:197](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L197)*

Sets `'reconnect'` event handler, which fired only one single time

**Parameters:**

Name | Type |
------ | ------ |
`event` | "reconnect" |
`listener` | [reconnect](pgpubsub#reconnect) |

**Returns:** *this*

▸ **once**(`event`: "message", `listener`: [message](pgpubsub#message)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:206](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L206)*

Sets `'message'` event handler, which fired only one single time

**Parameters:**

Name | Type |
------ | ------ |
`event` | "message" |
`listener` | [message](pgpubsub#message) |

**Returns:** *this*

▸ **once**(`event`: "notify", `listener`: [notify](pgpubsub#notify)): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:215](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L215)*

Sets `'notify'` event handler, which fired only one single time

**Parameters:**

Name | Type |
------ | ------ |
`event` | "notify" |
`listener` | [notify](pgpubsub#notify) |

**Returns:** *this*

▸ **once**(`event`: string | symbol, `listener`: function): *this*

*Overrides void*

*Defined in [src/PgPubSub.ts:224](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L224)*

Sets any unknown or user-defined event handler, which would fire only
one single time

**Parameters:**

▪ **event**: *string | symbol*

event name

▪ **listener**: *function*

event handler

▸ (...`args`: any[]): *void*

**Parameters:**

Name | Type |
------ | ------ |
`...args` | any[] |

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

*Defined in [src/PgPubSub.ts:379](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L379)*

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

*Defined in [src/PgPubSub.ts:396](https://github.com/imqueue/pg-pubsub/blob/f7a6473/src/PgPubSub.ts#L396)*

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
