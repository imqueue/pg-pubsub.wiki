# Class: NoLock

Implements no lock to be used with multi-listener approach

## Hierarchy

* **NoLock**

## Implements

* [AnyLock](../AnyLock)

## Index

### Methods

* [acquire](NoLock#acquire)
* [destroy](NoLock#destroy)
* [init](NoLock#init)
* [isAcquired](NoLock#isacquired)
* [onRelease](NoLock#onrelease)
* [release](NoLock#release)

## Methods

###  acquire

▸ **acquire**(): *Promise‹boolean›*

*Implementation of [AnyLock](../AnyLock)*

Always acquires, because it's no lock

**Returns:** *Promise‹boolean›*

___

###  destroy

▸ **destroy**(): *Promise‹void›*

*Implementation of [AnyLock](../AnyLock)*

Safely destroys this no lock

**Returns:** *Promise‹void›*

___

###  init

▸ **init**(): *Promise‹void›*

*Implementation of [AnyLock](../AnyLock)*

Init no lock

**Returns:** *Promise‹void›*

___

###  isAcquired

▸ **isAcquired**(): *boolean*

*Implementation of [AnyLock](../AnyLock)*

Always acquired, because it's no lock

**Returns:** *boolean*

___

###  onRelease

▸ **onRelease**(`handler`: function): *void*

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

*Implementation of [AnyLock](../AnyLock)*

Never releases, because it's no lock

**Returns:** *Promise‹void›*
