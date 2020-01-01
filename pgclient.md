# Interface: PgClient

Extends `pg.Client` with additional properties

## Hierarchy

* Client

  ↳ **PgClient**

## Index

### Constructors

* [constructor](pgclient#constructor)

### Properties

* [appName](pgclient#appname)
* [defaultMaxListeners](pgclient#static-defaultmaxlisteners)

### Methods

* [addListener](pgclient#addlistener)
* [connect](pgclient#connect)
* [copyFrom](pgclient#copyfrom)
* [copyTo](pgclient#copyto)
* [emit](pgclient#emit)
* [end](pgclient#end)
* [escapeIdentifier](pgclient#escapeidentifier)
* [escapeLiteral](pgclient#escapeliteral)
* [eventNames](pgclient#eventnames)
* [getMaxListeners](pgclient#getmaxlisteners)
* [listenerCount](pgclient#listenercount)
* [listeners](pgclient#listeners)
* [off](pgclient#off)
* [on](pgclient#on)
* [once](pgclient#once)
* [pauseDrain](pgclient#pausedrain)
* [prependListener](pgclient#prependlistener)
* [prependOnceListener](pgclient#prependoncelistener)
* [query](pgclient#query)
* [rawListeners](pgclient#rawlisteners)
* [removeAllListeners](pgclient#removealllisteners)
* [removeListener](pgclient#removelistener)
* [resumeDrain](pgclient#resumedrain)
* [setMaxListeners](pgclient#setmaxlisteners)
* [listenerCount](pgclient#static-listenercount)

## Constructors

###  constructor

\+ **new PgClient**(`config?`: string | ClientConfig): *[PgClient](pgclient)*

*Inherited from void*

*Overrides void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:214

**Parameters:**

Name | Type |
------ | ------ |
`config?` | string &#124; ClientConfig |

**Returns:** *[PgClient](pgclient)*

## Properties

###  appName

• **appName**: *string*

*Defined in [src/types/PgClient.ts:22](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/PgClient.ts#L22)*

___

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

###  connect

▸ **connect**(): *Promise‹void›*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:185

**Returns:** *Promise‹void›*

▸ **connect**(`callback`: function): *void*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:186

**Parameters:**

▪ **callback**: *function*

▸ (`err`: Error): *void*

**Parameters:**

Name | Type |
------ | ------ |
`err` | Error |

**Returns:** *void*

___

###  copyFrom

▸ **copyFrom**(`queryText`: string): *stream.Writable*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:198

**Parameters:**

Name | Type |
------ | ------ |
`queryText` | string |

**Returns:** *stream.Writable*

___

###  copyTo

▸ **copyTo**(`queryText`: string): *stream.Readable*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:199

**Parameters:**

Name | Type |
------ | ------ |
`queryText` | string |

**Returns:** *stream.Readable*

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

###  end

▸ **end**(): *Promise‹void›*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:217

**Returns:** *Promise‹void›*

▸ **end**(`callback`: function): *void*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:218

**Parameters:**

▪ **callback**: *function*

▸ (`err`: Error): *void*

**Parameters:**

Name | Type |
------ | ------ |
`err` | Error |

**Returns:** *void*

___

###  escapeIdentifier

▸ **escapeIdentifier**(`str`: string): *string*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:204

**Parameters:**

Name | Type |
------ | ------ |
`str` | string |

**Returns:** *string*

___

###  escapeLiteral

▸ **escapeLiteral**(`str`: string): *string*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:205

**Parameters:**

Name | Type |
------ | ------ |
`str` | string |

**Returns:** *string*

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

▸ **on**(`event`: "drain", `listener`: function): *this*

*Inherited from void*

*Overrides void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:207

**Parameters:**

▪ **event**: *"drain"*

▪ **listener**: *function*

▸ (): *void*

**Returns:** *this*

▸ **on**(`event`: "error" | "notice", `listener`: function): *this*

*Inherited from void*

*Overrides void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:208

**Parameters:**

▪ **event**: *"error" | "notice"*

▪ **listener**: *function*

▸ (`err`: Error): *void*

**Parameters:**

Name | Type |
------ | ------ |
`err` | Error |

**Returns:** *this*

▸ **on**(`event`: "notification", `listener`: function): *this*

*Inherited from void*

*Overrides void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:209

**Parameters:**

▪ **event**: *"notification"*

▪ **listener**: *function*

▸ (`message`: Notification): *void*

**Parameters:**

Name | Type |
------ | ------ |
`message` | Notification |

**Returns:** *this*

▸ **on**(`event`: "end", `listener`: function): *this*

*Inherited from void*

*Overrides void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:211

**Parameters:**

▪ **event**: *"end"*

▪ **listener**: *function*

▸ (): *void*

**Returns:** *this*

___

###  once

▸ **once**(`event`: string | symbol, `listener`: function): *this*

*Inherited from void*

*Overrides void*

Defined in node_modules/@types/node/events.d.ts:23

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

###  pauseDrain

▸ **pauseDrain**(): *void*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:201

**Returns:** *void*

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

###  query

▸ **query**<**T**>(`queryStream`: T): *T*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:188

**Type parameters:**

▪ **T**: *Submittable*

**Parameters:**

Name | Type |
------ | ------ |
`queryStream` | T |

**Returns:** *T*

▸ **query**<**R**, **I**>(`queryConfig`: QueryArrayConfig‹I›, `values?`: I): *Promise‹QueryArrayResult‹R››*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:190

**Type parameters:**

▪ **R**: *any[]*

▪ **I**: *any[]*

**Parameters:**

Name | Type |
------ | ------ |
`queryConfig` | QueryArrayConfig‹I› |
`values?` | I |

**Returns:** *Promise‹QueryArrayResult‹R››*

▸ **query**<**R**, **I**>(`queryConfig`: QueryConfig‹I›): *Promise‹QueryResult‹R››*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:191

**Type parameters:**

▪ **R**: *QueryResultRow*

▪ **I**: *any[]*

**Parameters:**

Name | Type |
------ | ------ |
`queryConfig` | QueryConfig‹I› |

**Returns:** *Promise‹QueryResult‹R››*

▸ **query**<**R**, **I**>(`queryTextOrConfig`: string | QueryConfig‹I›, `values?`: I): *Promise‹QueryResult‹R››*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:192

**Type parameters:**

▪ **R**: *QueryResultRow*

▪ **I**: *any[]*

**Parameters:**

Name | Type |
------ | ------ |
`queryTextOrConfig` | string &#124; QueryConfig‹I› |
`values?` | I |

**Returns:** *Promise‹QueryResult‹R››*

▸ **query**<**R**, **I**>(`queryConfig`: QueryArrayConfig‹I›, `callback`: function): *void*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:193

**Type parameters:**

▪ **R**: *any[]*

▪ **I**: *any[]*

**Parameters:**

▪ **queryConfig**: *QueryArrayConfig‹I›*

▪ **callback**: *function*

▸ (`err`: Error, `result`: QueryArrayResult‹R›): *void*

**Parameters:**

Name | Type |
------ | ------ |
`err` | Error |
`result` | QueryArrayResult‹R› |

**Returns:** *void*

▸ **query**<**R**, **I**>(`queryTextOrConfig`: string | QueryConfig‹I›, `callback`: function): *void*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:194

**Type parameters:**

▪ **R**: *QueryResultRow*

▪ **I**: *any[]*

**Parameters:**

▪ **queryTextOrConfig**: *string | QueryConfig‹I›*

▪ **callback**: *function*

▸ (`err`: Error, `result`: QueryResult‹R›): *void*

**Parameters:**

Name | Type |
------ | ------ |
`err` | Error |
`result` | QueryResult‹R› |

**Returns:** *void*

▸ **query**<**R**, **I**>(`queryText`: string, `values`: any[], `callback`: function): *void*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:195

**Type parameters:**

▪ **R**: *QueryResultRow*

▪ **I**: *any[]*

**Parameters:**

▪ **queryText**: *string*

▪ **values**: *any[]*

▪ **callback**: *function*

▸ (`err`: Error, `result`: QueryResult‹R›): *void*

**Parameters:**

Name | Type |
------ | ------ |
`err` | Error |
`result` | QueryResult‹R› |

**Returns:** *void*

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

###  resumeDrain

▸ **resumeDrain**(): *void*

*Inherited from void*

Defined in examples/single-listener/node_modules/@types/pg/index.d.ts:202

**Returns:** *void*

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
