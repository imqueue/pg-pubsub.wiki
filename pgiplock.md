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

* [channel](pgiplock#channel)
* [options](pgiplock#options)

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

\+ **new PgIpLock**(`channel`: string, `options`: [PgIpLockOptions](../pgiplockoptions)): *[PgIpLock](pgiplock.md)*

*Defined in [src/PgIpLock.ts:83](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/PgIpLock.ts#L83)*

**`constructor`** 

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`channel` | string | source channel name to manage locking on |
`options` | [PgIpLockOptions](../pgiplockoptions) | lock instantiate options  |

**Returns:** *[PgIpLock](pgiplock)*

## Properties

###  channel

• **channel**: *string*

*Defined in [src/PgIpLock.ts:91](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/PgIpLock.ts#L91)*

source channel name to manage locking on

___

###  options

• **options**: *[PgIpLockOptions](../pgiplockoptions)*

*Defined in [src/PgIpLock.ts:92](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/PgIpLock.ts#L92)*

lock instantiate options

## Accessors

### `Static` schemaName

• **get schemaName**(): *string*

*Defined in [src/PgIpLock.ts:56](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/PgIpLock.ts#L56)*

DB lock schema name getter

**Returns:** *string*

## Methods

###  acquire

▸ **acquire**(): *Promise‹boolean›*

*Implementation of [AnyLock](../anylock)*

*Defined in [src/PgIpLock.ts:159](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/PgIpLock.ts#L159)*

Acquires a lock on the current channel. Returns true on success,
false - otherwise

**Returns:** *Promise‹boolean›*

___

###  destroy

▸ **destroy**(): *Promise‹void›*

*Implementation of [AnyLock](../anylock)*

*Defined in [src/PgIpLock.ts:222](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/PgIpLock.ts#L222)*

Destroys this lock properly.

**Returns:** *Promise‹void›*

___

###  init

▸ **init**(): *Promise‹void›*

*Implementation of [AnyLock](../anylock)*

*Defined in [src/PgIpLock.ts:105](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/PgIpLock.ts#L105)*

Initializes inter-process locks storage in database and starts
listening of lock release events, as well as initializes lock
acquire retry timer.

**Returns:** *Promise‹void›*

___

###  isAcquired

▸ **isAcquired**(): *boolean*

*Implementation of [AnyLock](../anylock)*

*Defined in [src/PgIpLock.ts:213](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/PgIpLock.ts#L213)*

Returns current lock state, true if acquired, false - otherwise.

**Returns:** *boolean*

___

###  onRelease

▸ **onRelease**(`handler`: function): *void*

*Defined in [src/PgIpLock.ts:134](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/PgIpLock.ts#L134)*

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

*Defined in [src/PgIpLock.ts:194](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/PgIpLock.ts#L194)*

Releases acquired lock on this channel. After lock is released, another
running process or host would be able to acquire the lock.

**Returns:** *Promise‹void›*

___

### `Static` destroy

▸ **destroy**(): *Promise‹void›*

*Defined in [src/PgIpLock.ts:65](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/PgIpLock.ts#L65)*

Calls destroy() on all created instances at a time

**Returns:** *Promise‹void›*

___

### `Static` hasInstances

▸ **hasInstances**(): *boolean*

*Defined in [src/PgIpLock.ts:76](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/PgIpLock.ts#L76)*

Returns true if at least one instance was created, false - otherwise

**Returns:** *boolean*
