# Class: PgChannelEmitter

Implements event emitting/subscribing on PostgreSQL LISTEN/NOTIFY
named channels.

## Hierarchy

* EventEmitter

  ↳ **PgChannelEmitter**

## Index

### Events

* [channel](pgchannelemitter#channel)

### Properties

* [defaultMaxListeners](pgchannelemitter#static-defaultmaxlisteners)

### Methods

* [addListener](pgchannelemitter#addlistener)
* [emit](pgchannelemitter#emit)
* [eventNames](pgchannelemitter#eventnames)
* [getMaxListeners](pgchannelemitter#getmaxlisteners)
* [listenerCount](pgchannelemitter#listenercount)
* [listeners](pgchannelemitter#listeners)
* [off](pgchannelemitter#off)
* [on](pgchannelemitter#on)
* [once](pgchannelemitter#once)
* [prependListener](pgchannelemitter#prependlistener)
* [prependOnceListener](pgchannelemitter#prependoncelistener)
* [rawListeners](pgchannelemitter#rawlisteners)
* [removeAllListeners](pgchannelemitter#removealllisteners)
* [removeListener](pgchannelemitter#removelistener)
* [setMaxListeners](pgchannelemitter#setmaxlisteners)
* [listenerCount](pgchannelemitter#static-listenercount)

## Events

###  channel

• **channel**(`payload`: [AnyJson](../globals#anyjson)): *void*

*Defined in [src/types/events.ts:26](https://github.com/imqueue/pg-pubsub/blob/1d0e219/src/types/events.ts#L26)*

Channel listener event, occurs whenever the listening channel gets a new
payload message.

**`asmemberof`** PgChannelEmitter

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`payload` | [AnyJson](../globals#anyjson) | event payload  |

**Returns:** *void*

## Properties

### `Static` defaultMaxListeners

▪ **defaultMaxListeners**: *number*

*Inherited from void*

Defined in node_modules/@types/node/events.d.ts:19

## Methods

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

▸ **on**(`channelName`: string, `listener`: [channel](pgchannelemitter#channel)): *this*

*Overrides void*

*Defined in [src/PgChannelEmitter.ts:27](https://github.com/imqueue/pg-pubsub/blob/1d0e219/src/PgChannelEmitter.ts#L27)*

Sets channel listener event handler

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`channelName` | string | channel name to listen |
`listener` | [channel](pgchannelemitter#channel) | channel event handler |

**Returns:** *this*

___

###  once

▸ **once**(`channelName`: string, `listener`: [channel](pgchannelemitter#channel)): *this*

*Overrides void*

*Defined in [src/PgChannelEmitter.ts:36](https://github.com/imqueue/pg-pubsub/blob/1d0e219/src/PgChannelEmitter.ts#L36)*

Sets channel listener event handler which will be fired only one time

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`channelName` | string | channel name to listen |
`listener` | [channel](pgchannelemitter#channel) | channel event handler |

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
