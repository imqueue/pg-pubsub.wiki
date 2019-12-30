# Class: PgIpLock

Implements manageable inter-process locking mechanism over
existing PostgreSQL connection for a given `LISTEN` channel.

It uses periodic locks acquire retries and implements graceful shutdown
using `SIGINT`, `SIGTERM` and `SIGABRT` OS signals, by which safely releases
an acquired lock, which causes an event to other similar running instances
on another processes (or on another hosts) to capture free lock.

By running inside Docker containers this would work flawlessly on
implementation auto-scaling services, as docker destroys containers
gracefully.

Currently, the only known issue could happen only if, for example, database
or software (or hardware) in the middle will cause a silent disconnect. For
some period of time, despite the fact that there are other live potential
listeners some messages can go into void. This time period can be tuned by
bypassing wanted `acquireInterval` argument. By the way, take into account
that too short period and number of running services may cause huge flood of
lock acquire requests to a database, so selecting the proper number should be
a thoughtful trade-off between overall system load and reliability level.

Usually you do not need instantiate this class directly - it will be done
by a PgPubSub instances on their needs. Therefore, you may re-use this piece
of code in some other implementations, so it is exported as is.

## Hierarchy

* **PgIpLock**

## Implements

* [AnyLock](../anylock)

## Index

### Constructors

* [constructor](pgiplock#constructor)

### Properties

* [acquireInterval](pgiplock#acquireinterval)
* [channel](pgiplock#channel)
* [logger](pgiplock#logger)
* [pgClient](pgiplock#pgclient)

### Accessors

* [schemaName](pgiplock#static-schemaname)

### Methods

* [acquire](pgiplock#acquire)
* [destroy](pgiplock#destroy)
* [init](pgiplock#init)
* [isAcquired](pgiplock#isacquired)
* [onRelease](pgiplock#onrelease)
* [release](pgiplock#release)
* [destroy](pgiplock#static-destroy)
* [hasInstances](pgiplock#static-hasinstances)

## Constructors

###  constructor

\+ **new PgIpLock**(`channel`: string, `pgClient`: [PgClient](../pgclient), `logger`: [AnyLogger](../anylogger.md), `acquireInterval`: number): *[PgIpLock](pgiplock.md)*

*Defined in [src/PgIpLock.ts:82](https://github.com/imqueue/pg-pubsub/blob/9e2b6ac/src/PgIpLock.ts#L82)*

**`constructor`** 

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`channel` | string | source channel name to manage locking on |
`pgClient` | [PgClient](../pgclient) | PostgreSQL client |
`logger` | [AnyLogger](../anylogger) | logger |
`acquireInterval` | number | interval in milliseconds to try acquire  |

**Returns:** *[PgIpLock](pgiplock)*

## Properties

###  acquireInterval

• **acquireInterval**: *number*

*Defined in [src/PgIpLock.ts:95](https://github.com/imqueue/pg-pubsub/blob/9e2b6ac/src/PgIpLock.ts#L95)*

interval in milliseconds to try acquire

___

###  channel

• **channel**: *string*

*Defined in [src/PgIpLock.ts:92](https://github.com/imqueue/pg-pubsub/blob/9e2b6ac/src/PgIpLock.ts#L92)*

source channel name to manage locking on

___

###  logger

• **logger**: *[AnyLogger](../anylogger)*

*Defined in [src/PgIpLock.ts:94](https://github.com/imqueue/pg-pubsub/blob/9e2b6ac/src/PgIpLock.ts#L94)*

logger

___

###  pgClient

• **pgClient**: *[PgClient](../pgclient)*

*Defined in [src/PgIpLock.ts:93](https://github.com/imqueue/pg-pubsub/blob/9e2b6ac/src/PgIpLock.ts#L93)*

PostgreSQL client

## Accessors

### `Static` schemaName

• **get schemaName**(): *string*

*Defined in [src/PgIpLock.ts:55](https://github.com/imqueue/pg-pubsub/blob/9e2b6ac/src/PgIpLock.ts#L55)*

DB lock schema name getter

**Returns:** *string*

## Methods

###  acquire

▸ **acquire**(): *Promise‹boolean›*

*Implementation of [AnyLock](../anylock)*

*Defined in [src/PgIpLock.ts:163](https://github.com/imqueue/pg-pubsub/blob/9e2b6ac/src/PgIpLock.ts#L163)*

Acquires a lock on the current channel. Returns true on success,
false - otherwise

**Returns:** *Promise‹boolean›*

___

###  destroy

▸ **destroy**(): *Promise‹void›*

*Implementation of [AnyLock](../anylock)*

*Defined in [src/PgIpLock.ts:227](https://github.com/imqueue/pg-pubsub/blob/9e2b6ac/src/PgIpLock.ts#L227)*

Destroys this lock properly. After destroy, it should be removed from
memory or it can behave unpredictably.

**Returns:** *Promise‹void›*

___

###  init

▸ **init**(): *Promise‹void›*

*Implementation of [AnyLock](../anylock)*

*Defined in [src/PgIpLock.ts:108](https://github.com/imqueue/pg-pubsub/blob/9e2b6ac/src/PgIpLock.ts#L108)*

Initializes inter-process locks storage in database and starts
listening of lock release events, as well as initializes lock
acquire retry timer.

**Returns:** *Promise‹void›*

___

###  isAcquired

▸ **isAcquired**(): *boolean*

*Implementation of [AnyLock](../anylock)*

*Defined in [src/PgIpLock.ts:217](https://github.com/imqueue/pg-pubsub/blob/9e2b6ac/src/PgIpLock.ts#L217)*

Returns current lock state, true if acquired, false - otherwise.

**Returns:** *boolean*

___

###  onRelease

▸ **onRelease**(`handler`: function): *void*

*Defined in [src/PgIpLock.ts:138](https://github.com/imqueue/pg-pubsub/blob/9e2b6ac/src/PgIpLock.ts#L138)*

This would provide release handler which will be called once the
lock is released and the channel name would be bypassed to a given
handler

**Parameters:**

▪ **handler**: *function*

▸ (`channel`: string): *void*

**Parameters:**

Name | Type |
------ | ------ |
`channel` | string |

**Returns:** *void*

___

###  release

▸ **release**(): *Promise‹void›*

*Implementation of [AnyLock](../anylock)*

*Defined in [src/PgIpLock.ts:198](https://github.com/imqueue/pg-pubsub/blob/9e2b6ac/src/PgIpLock.ts#L198)*

Releases acquired lock on this channel. After lock is released, another
running process or host would be able to acquire the lock.

**Returns:** *Promise‹void›*

___

### `Static` destroy

▸ **destroy**(): *Promise‹void›*

*Defined in [src/PgIpLock.ts:64](https://github.com/imqueue/pg-pubsub/blob/9e2b6ac/src/PgIpLock.ts#L64)*

Calls destroy() on all created instances at a time

**Returns:** *Promise‹void›*

___

### `Static` hasInstances

▸ **hasInstances**(): *boolean*

*Defined in [src/PgIpLock.ts:75](https://github.com/imqueue/pg-pubsub/blob/9e2b6ac/src/PgIpLock.ts#L75)*

Returns true if at least one instance was created, false - otherwise

**Returns:** *boolean*
