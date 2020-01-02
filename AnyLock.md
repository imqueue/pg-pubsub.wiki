# Interface: AnyLock

Lock implementation interface to follow

## Hierarchy

* **AnyLock**

## Implemented by

* [NoLock](../NoLock)
* [PgIpLock](../PgIpLock)

## Index

### Methods

* [acquire](AnyLock#acquire)
* [destroy](AnyLock#destroy)
* [init](AnyLock#init)
* [isAcquired](AnyLock#isacquired)
* [onRelease](AnyLock#onrelease)
* [release](AnyLock#release)

## Methods

###  acquire

▸ **acquire**(): *Promise‹boolean›*

Implements lock acquire logic asynchronously

**Returns:** *Promise‹boolean›*

___

###  destroy

▸ **destroy**(): *Promise‹void›*

Implements lock safe destruction asynchronously

**Returns:** *Promise‹void›*

___

###  init

▸ **init**(): *Promise‹void›*

Must initialize lock asynchronously

**Returns:** *Promise‹void›*

___

###  isAcquired

▸ **isAcquired**(): *boolean*

Implements lock acquire verification asynchronously

**Returns:** *boolean*

___

###  onRelease

▸ **onRelease**(`handler`: function): *void*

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

Implements lock release logic asynchronously

**Returns:** *Promise‹void›*
