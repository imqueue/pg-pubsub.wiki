# Interface: AnyLock

Lock implementation interface to follow

## Hierarchy

* **AnyLock**

## Implemented by

* [NoLock](../nolock)
* [PgIpLock](../pgiplock)

## Index

### Methods

* [acquire](anylock#acquire)
* [destroy](anylock#destroy)
* [init](anylock#init)
* [isAcquired](anylock#isacquired)
* [onRelease](anylock#onrelease)
* [release](anylock#release)

## Methods

###  acquire

▸ **acquire**(): *Promise‹boolean›*

*Defined in [src/types/AnyLock.ts:28](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/AnyLock.ts#L28)*

Implements lock acquire logic asynchronously

**Returns:** *Promise‹boolean›*

___

###  destroy

▸ **destroy**(): *Promise‹void›*

*Defined in [src/types/AnyLock.ts:43](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/AnyLock.ts#L43)*

Implements lock safe destruction asynchronously

**Returns:** *Promise‹void›*

___

###  init

▸ **init**(): *Promise‹void›*

*Defined in [src/types/AnyLock.ts:23](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/AnyLock.ts#L23)*

Must initialize lock asynchronously

**Returns:** *Promise‹void›*

___

###  isAcquired

▸ **isAcquired**(): *boolean*

*Defined in [src/types/AnyLock.ts:38](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/AnyLock.ts#L38)*

Implements lock acquire verification asynchronously

**Returns:** *boolean*

___

###  onRelease

▸ **onRelease**(`handler`: function): *void*

*Defined in [src/types/AnyLock.ts:50](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/AnyLock.ts#L50)*

Implements lock release handler upset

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

*Defined in [src/types/AnyLock.ts:33](https://github.com/imqueue/pg-pubsub/blob/f8f91d9/src/types/AnyLock.ts#L33)*

Implements lock release logic asynchronously

**Returns:** *Promise‹void›*
