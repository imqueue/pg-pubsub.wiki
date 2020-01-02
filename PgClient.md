# Interface: PgClient

Extends `pg.Client` with additional properties

## Hierarchy

* Client

  ↳ **PgClient**

## Index

### Constructors

* [constructor](PgClient#constructor)

### Properties

* [appName](PgClient#appname)
* [defaultMaxListeners](PgClient#static-defaultmaxlisteners)

### Methods

* [addListener](PgClient#addlistener)
* [connect](PgClient#connect)
* [copyFrom](PgClient#copyfrom)
* [copyTo](PgClient#copyto)
* [emit](PgClient#emit)
* [end](PgClient#end)
* [escapeIdentifier](PgClient#escapeidentifier)
* [escapeLiteral](PgClient#escapeliteral)
* [eventNames](PgClient#eventnames)
* [getMaxListeners](PgClient#getmaxlisteners)
* [listenerCount](PgClient#listenercount)
* [listeners](PgClient#listeners)
* [off](PgClient#off)
* [on](PgClient#on)
* [once](PgClient#once)
* [pauseDrain](PgClient#pausedrain)
* [prependListener](PgClient#prependlistener)
* [prependOnceListener](PgClient#prependoncelistener)
* [query](PgClient#query)
* [rawListeners](PgClient#rawlisteners)
* [removeAllListeners](PgClient#removealllisteners)
* [removeListener](PgClient#removelistener)
* [resumeDrain](PgClient#resumedrain)
* [setMaxListeners](PgClient#setmaxlisteners)
* [listenerCount](PgClient#static-listenercount)

## Constructors

###  constructor

\+ **new PgClient**(`config?`: string | ClientConfig): *[PgClient](PgClient)*

*Inherited from void*

*Overrides void*

**Parameters:**

Name | Type |
------ | ------ |
`config?` | string &#124; ClientConfig |

**Returns:** *[PgClient](PgClient)*

## Properties

###  appName

• **appName**: *string*

___

### `Static` defaultMaxListeners

▪ **defaultMaxListeners**: *number*

*Inherited from void*

## Methods

###  addListener

▸ **addListener**(`event`: string | symbol, `listener`: function): *this*

*Inherited from void*

*Overrides void*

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

**Returns:** *Promise‹void›*

▸ **connect**(`callback`: function): *void*

*Inherited from void*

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

**Parameters:**

Name | Type |
------ | ------ |
`queryText` | string |

**Returns:** *stream.Writable*

___

###  copyTo

▸ **copyTo**(`queryText`: string): *stream.Readable*

*Inherited from void*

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

**Returns:** *Promise‹void›*

▸ **end**(`callback`: function): *void*

*Inherited from void*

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

**Parameters:**

Name | Type |
------ | ------ |
`str` | string |

**Returns:** *string*

___

###  escapeLiteral

▸ **escapeLiteral**(`str`: string): *string*

*Inherited from void*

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

**Returns:** *Array‹string | symbol›*

___

###  getMaxListeners

▸ **getMaxListeners**(): *number*

*Inherited from void*

*Overrides void*

**Returns:** *number*

___

###  listenerCount

▸ **listenerCount**(`type`: string | symbol): *number*

*Inherited from void*

*Overrides void*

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

**Parameters:**

▪ **event**: *"drain"*

▪ **listener**: *function*

▸ (): *void*

**Returns:** *this*

▸ **on**(`event`: "error" | "notice", `listener`: function): *this*

*Inherited from void*

*Overrides void*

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

**Returns:** *void*

___

###  prependListener

▸ **prependListener**(`event`: string | symbol, `listener`: function): *this*

*Inherited from void*

*Overrides void*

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

**Type parameters:**

▪ **T**: *Submittable*

**Parameters:**

Name | Type |
------ | ------ |
`queryStream` | T |

**Returns:** *T*

▸ **query**<**R**, **I**>(`queryConfig`: QueryArrayConfig‹I›, `values?`: I): *Promise‹QueryArrayResult‹R››*

*Inherited from void*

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

**Returns:** *void*

___

###  setMaxListeners

▸ **setMaxListeners**(`n`: number): *this*

*Inherited from void*

*Overrides void*

**Parameters:**

Name | Type |
------ | ------ |
`n` | number |

**Returns:** *this*

___

### `Static` listenerCount

▸ **listenerCount**(`emitter`: EventEmitter, `event`: string | symbol): *number*

*Inherited from void*

**`deprecated`** since v4.0.0

**Parameters:**

Name | Type |
------ | ------ |
`emitter` | EventEmitter |
`event` | string &#124; symbol |

**Returns:** *number*
