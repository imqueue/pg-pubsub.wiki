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

## Constructors

###  constructor

\+ **new PgClient**(`config?`: string | ClientConfig): *[PgClient](PgClient)*

*Inherited from [PgClient](PgClient).[constructor](PgClient.md#constructor)*

*Overrides void*

**Parameters:**

Name | Type |
------ | ------ |
`config?` | string &#124; ClientConfig |

**Returns:** *[PgClient](PgClient)*

## Properties

###  appName

• **appName**: *string*

## Methods

###  addListener

▸ **addListener**(`event`: string | symbol, `listener`: function): *this*

*Inherited from [PgClient](PgClient).[addListener](PgClient.md#addlistener)*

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

*Inherited from [PgClient](PgClient).[connect](PgClient.md#connect)*

**Returns:** *Promise‹void›*

▸ **connect**(`callback`: function): *void*

*Inherited from [PgClient](PgClient).[connect](PgClient.md#connect)*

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

*Inherited from [PgClient](PgClient).[copyFrom](PgClient.md#copyfrom)*

**Parameters:**

Name | Type |
------ | ------ |
`queryText` | string |

**Returns:** *stream.Writable*

___

###  copyTo

▸ **copyTo**(`queryText`: string): *stream.Readable*

*Inherited from [PgClient](PgClient).[copyTo](PgClient.md#copyto)*

**Parameters:**

Name | Type |
------ | ------ |
`queryText` | string |

**Returns:** *stream.Readable*

___

###  emit

▸ **emit**(`event`: string | symbol, ...`args`: any[]): *boolean*

*Inherited from [PgClient](PgClient).[emit](PgClient.md#emit)*

**Parameters:**

Name | Type |
------ | ------ |
`event` | string &#124; symbol |
`...args` | any[] |

**Returns:** *boolean*

___

###  end

▸ **end**(): *Promise‹void›*

*Inherited from [PgClient](PgClient).[end](PgClient.md#end)*

**Returns:** *Promise‹void›*

▸ **end**(`callback`: function): *void*

*Inherited from [PgClient](PgClient).[end](PgClient.md#end)*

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

*Inherited from [PgClient](PgClient).[escapeIdentifier](PgClient.md#escapeidentifier)*

**Parameters:**

Name | Type |
------ | ------ |
`str` | string |

**Returns:** *string*

___

###  escapeLiteral

▸ **escapeLiteral**(`str`: string): *string*

*Inherited from [PgClient](PgClient).[escapeLiteral](PgClient.md#escapeliteral)*

**Parameters:**

Name | Type |
------ | ------ |
`str` | string |

**Returns:** *string*

___

###  eventNames

▸ **eventNames**(): *[Array](JsonArray#array)‹string | symbol›*

*Inherited from [PgClient](PgClient).[eventNames](PgClient.md#eventnames)*

**Returns:** *[Array](JsonArray#array)‹string | symbol›*

___

###  getMaxListeners

▸ **getMaxListeners**(): *number*

*Inherited from [PgClient](PgClient).[getMaxListeners](PgClient.md#getmaxlisteners)*

**Returns:** *number*

___

###  listenerCount

▸ **listenerCount**(`type`: string | symbol): *number*

*Inherited from [PgClient](PgClient).[listenerCount](PgClient.md#listenercount)*

**Parameters:**

Name | Type |
------ | ------ |
`type` | string &#124; symbol |

**Returns:** *number*

___

###  listeners

▸ **listeners**(`event`: string | symbol): *Function[]*

*Inherited from [PgClient](PgClient).[listeners](PgClient.md#listeners)*

**Parameters:**

Name | Type |
------ | ------ |
`event` | string &#124; symbol |

**Returns:** *Function[]*

___

###  off

▸ **off**(`event`: string | symbol, `listener`: function): *this*

*Inherited from [PgClient](PgClient).[off](PgClient.md#off)*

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

*Inherited from [PgClient](PgClient).[on](PgClient.md#on)*

*Overrides void*

**Parameters:**

▪ **event**: *"drain"*

▪ **listener**: *function*

▸ (): *void*

**Returns:** *this*

▸ **on**(`event`: "error" | "notice", `listener`: function): *this*

*Inherited from [PgClient](PgClient).[on](PgClient.md#on)*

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

*Inherited from [PgClient](PgClient).[on](PgClient.md#on)*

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

*Inherited from [PgClient](PgClient).[on](PgClient.md#on)*

*Overrides void*

**Parameters:**

▪ **event**: *"end"*

▪ **listener**: *function*

▸ (): *void*

**Returns:** *this*

___

###  once

▸ **once**(`event`: string | symbol, `listener`: function): *this*

*Inherited from [PgClient](PgClient).[once](PgClient.md#once)*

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

*Inherited from [PgClient](PgClient).[pauseDrain](PgClient.md#pausedrain)*

**Returns:** *void*

___

###  prependListener

▸ **prependListener**(`event`: string | symbol, `listener`: function): *this*

*Inherited from [PgClient](PgClient).[prependListener](PgClient.md#prependlistener)*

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

*Inherited from [PgClient](PgClient).[prependOnceListener](PgClient.md#prependoncelistener)*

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

*Inherited from [PgClient](PgClient).[query](PgClient.md#query)*

**Type parameters:**

▪ **T**: *Submittable*

**Parameters:**

Name | Type |
------ | ------ |
`queryStream` | T |

**Returns:** *T*

▸ **query**<**R**, **I**>(`queryConfig`: QueryArrayConfig‹I›, `values?`: I): *Promise‹QueryArrayResult‹R››*

*Inherited from [PgClient](PgClient).[query](PgClient.md#query)*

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

*Inherited from [PgClient](PgClient).[query](PgClient.md#query)*

**Type parameters:**

▪ **R**: *QueryResultRow*

▪ **I**: *any[]*

**Parameters:**

Name | Type |
------ | ------ |
`queryConfig` | QueryConfig‹I› |

**Returns:** *Promise‹QueryResult‹R››*

▸ **query**<**R**, **I**>(`queryTextOrConfig`: string | QueryConfig‹I›, `values?`: I): *Promise‹QueryResult‹R››*

*Inherited from [PgClient](PgClient).[query](PgClient.md#query)*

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

*Inherited from [PgClient](PgClient).[query](PgClient.md#query)*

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

*Inherited from [PgClient](PgClient).[query](PgClient.md#query)*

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

*Inherited from [PgClient](PgClient).[query](PgClient.md#query)*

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

*Inherited from [PgClient](PgClient).[rawListeners](PgClient.md#rawlisteners)*

**Parameters:**

Name | Type |
------ | ------ |
`event` | string &#124; symbol |

**Returns:** *Function[]*

___

###  removeAllListeners

▸ **removeAllListeners**(`event?`: string | symbol): *this*

*Inherited from [PgClient](PgClient).[removeAllListeners](PgClient.md#removealllisteners)*

**Parameters:**

Name | Type |
------ | ------ |
`event?` | string &#124; symbol |

**Returns:** *this*

___

###  removeListener

▸ **removeListener**(`event`: string | symbol, `listener`: function): *this*

*Inherited from [PgClient](PgClient).[removeListener](PgClient.md#removelistener)*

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

*Inherited from [PgClient](PgClient).[resumeDrain](PgClient.md#resumedrain)*

**Returns:** *void*

___

###  setMaxListeners

▸ **setMaxListeners**(`n`: number): *this*

*Inherited from [PgClient](PgClient).[setMaxListeners](PgClient.md#setmaxlisteners)*

**Parameters:**

Name | Type |
------ | ------ |
`n` | number |

**Returns:** *this*
