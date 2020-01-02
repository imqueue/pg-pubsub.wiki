# Class: NoLock

Implements no lock to be used with multi-listener approach

## Hierarchy

* **NoLock**

## Implements

* [AnyLock](../anylock)

## Index

### Methods

* [acquire](nolock#acquire)
* [destroy](nolock#destroy)
* [init](nolock#init)
* [isAcquired](nolock#isacquired)
* [onRelease](nolock#onrelease)
* [release](nolock#release)

## Methods

###  acquire

▸ **acquire**(): *Promise‹boolean›*

*Implementation of [AnyLock](../anylock)*

Always acquires, because it's no lock

**Returns:** *Promise‹boolean›*

___

###  destroy

▸ **destroy**(): *Promise‹void›*

*Implementation of [AnyLock](../anylock)*

Safely destroys this no lock

**Returns:** *Promise‹void›*

___

###  init

▸ **init**(): *Promise‹void›*

*Implementation of [AnyLock](../anylock)*

Init no lock

**Returns:** *Promise‹void›*

___

###  isAcquired

▸ **isAcquired**(): *boolean*

*Implementation of [AnyLock](../anylock)*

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

*Implementation of [AnyLock](../anylock)*

Never releases, because it's no lock

**Returns:** *Promise‹void›*
