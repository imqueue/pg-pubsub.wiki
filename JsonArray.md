# Interface: JsonArray

Represents JSON-serializable array

## Hierarchy

* [Array](JsonArray#array)‹[AnyJson](../globals.md#anyjson)›

  ↳ **JsonArray**

## Indexable

* \[ **n**: *number*\]: [AnyJson](../globals#anyjson)

Represents JSON-serializable array

## Index

### Properties

* [Array](JsonArray#array)
* [length](JsonArray#length)

### Methods

* [[Symbol.iterator]](JsonArray#[symbol.iterator])
* [[Symbol.unscopables]](JsonArray#[symbol.unscopables])
* [concat](JsonArray#concat)
* [copyWithin](JsonArray#copywithin)
* [entries](JsonArray#entries)
* [every](JsonArray#every)
* [fill](JsonArray#fill)
* [filter](JsonArray#filter)
* [find](JsonArray#find)
* [findIndex](JsonArray#findindex)
* [flat](JsonArray#flat)
* [flatMap](JsonArray#flatmap)
* [forEach](JsonArray#foreach)
* [includes](JsonArray#includes)
* [indexOf](JsonArray#indexof)
* [join](JsonArray#join)
* [keys](JsonArray#keys)
* [lastIndexOf](JsonArray#lastindexof)
* [map](JsonArray#map)
* [pop](JsonArray#pop)
* [push](JsonArray#push)
* [reduce](JsonArray#reduce)
* [reduceRight](JsonArray#reduceright)
* [reverse](JsonArray#reverse)
* [shift](JsonArray#shift)
* [slice](JsonArray#slice)
* [some](JsonArray#some)
* [sort](JsonArray#sort)
* [splice](JsonArray#splice)
* [toLocaleString](JsonArray#tolocalestring)
* [toString](JsonArray#tostring)
* [unshift](JsonArray#unshift)
* [values](JsonArray#values)

## Properties

###  Array

• **Array**: *ArrayConstructor*

___

###  length

• **length**: *number*

*Inherited from [JsonArray](JsonArray).[length](JsonArray.md#length)*

Gets or sets the length of the array. This is a number one higher than the highest element defined in an array.

## Methods

###  [Symbol.iterator]

▸ **[Symbol.iterator]**(): *IterableIterator‹[AnyJson](../globals#anyjson)›*

*Inherited from [JsonArray](JsonArray).[[Symbol.iterator]](JsonArray.md#[symbol.iterator])*

Iterator

**Returns:** *IterableIterator‹[AnyJson](../globals#anyjson)›*

___

###  [Symbol.unscopables]

▸ **[Symbol.unscopables]**(): *object*

*Inherited from [JsonArray](JsonArray).[[Symbol.unscopables]](JsonArray.md#[symbol.unscopables])*

Returns an object whose properties have the value 'true'
when they will be absent when used in a 'with' statement.

**Returns:** *object*

* **copyWithin**: *boolean*

* **entries**: *boolean*

* **fill**: *boolean*

* **find**: *boolean*

* **findIndex**: *boolean*

* **keys**: *boolean*

* **values**: *boolean*

___

###  concat

▸ **concat**(...`items`: ConcatArray‹[AnyJson](../globals#anyjson)›[]): *[AnyJson](../globals.md#anyjson)[]*

*Inherited from [JsonArray](JsonArray).[concat](JsonArray.md#concat)*

Combines two or more arrays.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`...items` | ConcatArray‹[AnyJson](../globals#anyjson)›[] | Additional items to add to the end of array1.  |

**Returns:** *[AnyJson](../globals#anyjson)[]*

▸ **concat**(...`items`: T | ConcatArray‹T›[]): *[AnyJson](../globals#anyjson)[]*

*Inherited from [JsonArray](JsonArray).[concat](JsonArray.md#concat)*

Combines two or more arrays.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`...items` | T &#124; ConcatArray‹T›[] | Additional items to add to the end of array1.  |

**Returns:** *[AnyJson](../globals#anyjson)[]*

___

###  copyWithin

▸ **copyWithin**(`target`: number, `start`: number, `end?`: undefined | number): *this*

*Inherited from [JsonArray](JsonArray).[copyWithin](JsonArray.md#copywithin)*

Returns the this object after copying a section of the array identified by start and end
to the same array starting at position target

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`target` | number | If target is negative, it is treated as length+target where length is the length of the array. |
`start` | number | If start is negative, it is treated as length+start. If end is negative, it is treated as length+end. |
`end?` | undefined &#124; number | If not specified, length of the this object is used as its default value.  |

**Returns:** *this*

___

###  entries

▸ **entries**(): *IterableIterator‹[number, [AnyJson](../globals#anyjson)]›*

*Inherited from [JsonArray](JsonArray).[entries](JsonArray.md#entries)*

Returns an iterable of key, value pairs for every entry in the array

**Returns:** *IterableIterator‹[number, [AnyJson](../globals#anyjson)]›*

___

###  every

▸ **every**(`callbackfn`: function, `thisArg?`: any): *boolean*

*Inherited from [JsonArray](JsonArray).[every](JsonArray.md#every)*

Determines whether all the members of an array satisfy the specified test.

**Parameters:**

▪ **callbackfn**: *function*

A function that accepts up to three arguments. The every method calls
the callbackfn function for each element in the array until the callbackfn returns a value
which is coercible to the Boolean value false, or until the end of the array.

▸ (`value`: [AnyJson](../globals#anyjson), `index`: number, `array`: [AnyJson](../globals.md#anyjson)[]): *unknown*

**Parameters:**

Name | Type |
------ | ------ |
`value` | [AnyJson](../globals#anyjson) |
`index` | number |
`array` | [AnyJson](../globals#anyjson)[] |

▪`Optional`  **thisArg**: *any*

An object to which the this keyword can refer in the callbackfn function.
If thisArg is omitted, undefined is used as the this value.

**Returns:** *boolean*

___

###  fill

▸ **fill**(`value`: [AnyJson](../globals#anyjson), `start?`: undefined | number, `end?`: undefined | number): *this*

*Inherited from [JsonArray](JsonArray).[fill](JsonArray.md#fill)*

Returns the this object after filling the section identified by start and end with value

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`value` | [AnyJson](../globals#anyjson) | value to fill array section with |
`start?` | undefined &#124; number | index to start filling the array at. If start is negative, it is treated as length+start where length is the length of the array. |
`end?` | undefined &#124; number | index to stop filling the array at. If end is negative, it is treated as length+end.  |

**Returns:** *this*

___

###  filter

▸ **filter**<**S**>(`callbackfn`: function, `thisArg?`: any): *S[]*

*Inherited from [JsonArray](JsonArray).[filter](JsonArray.md#filter)*

Returns the elements of an array that meet the condition specified in a callback function.

**Type parameters:**

▪ **S**: *[AnyJson](../globals#anyjson)*

**Parameters:**

▪ **callbackfn**: *function*

A function that accepts up to three arguments. The filter method calls the callbackfn function one time for each element in the array.

▸ (`value`: [AnyJson](../globals#anyjson), `index`: number, `array`: [AnyJson](../globals.md#anyjson)[]): *value is S*

**Parameters:**

Name | Type |
------ | ------ |
`value` | [AnyJson](../globals#anyjson) |
`index` | number |
`array` | [AnyJson](../globals#anyjson)[] |

▪`Optional`  **thisArg**: *any*

An object to which the this keyword can refer in the callbackfn function. If thisArg is omitted, undefined is used as the this value.

**Returns:** *S[]*

▸ **filter**(`callbackfn`: function, `thisArg?`: any): *[AnyJson](../globals#anyjson)[]*

*Inherited from [JsonArray](JsonArray).[filter](JsonArray.md#filter)*

Returns the elements of an array that meet the condition specified in a callback function.

**Parameters:**

▪ **callbackfn**: *function*

A function that accepts up to three arguments. The filter method calls the callbackfn function one time for each element in the array.

▸ (`value`: [AnyJson](../globals#anyjson), `index`: number, `array`: [AnyJson](../globals.md#anyjson)[]): *unknown*

**Parameters:**

Name | Type |
------ | ------ |
`value` | [AnyJson](../globals#anyjson) |
`index` | number |
`array` | [AnyJson](../globals#anyjson)[] |

▪`Optional`  **thisArg**: *any*

An object to which the this keyword can refer in the callbackfn function. If thisArg is omitted, undefined is used as the this value.

**Returns:** *[AnyJson](../globals#anyjson)[]*

___

###  find

▸ **find**<**S**>(`predicate`: function, `thisArg?`: any): *S | undefined*

*Inherited from [JsonArray](JsonArray).[find](JsonArray.md#find)*

Returns the value of the first element in the array where predicate is true, and undefined
otherwise.

**Type parameters:**

▪ **S**: *[AnyJson](../globals#anyjson)*

**Parameters:**

▪ **predicate**: *function*

find calls predicate once for each element of the array, in ascending
order, until it finds one where predicate returns true. If such an element is found, find
immediately returns that element value. Otherwise, find returns undefined.

▸ (`this`: void, `value`: [AnyJson](../globals#anyjson), `index`: number, `obj`: [AnyJson](../globals.md#anyjson)[]): *value is S*

**Parameters:**

Name | Type |
------ | ------ |
`this` | void |
`value` | [AnyJson](../globals#anyjson) |
`index` | number |
`obj` | [AnyJson](../globals#anyjson)[] |

▪`Optional`  **thisArg**: *any*

If provided, it will be used as the this value for each invocation of
predicate. If it is not provided, undefined is used instead.

**Returns:** *S | undefined*

▸ **find**(`predicate`: function, `thisArg?`: any): *[AnyJson](../globals#anyjson) | undefined*

*Inherited from [JsonArray](JsonArray).[find](JsonArray.md#find)*

**Parameters:**

▪ **predicate**: *function*

▸ (`value`: [AnyJson](../globals#anyjson), `index`: number, `obj`: [AnyJson](../globals.md#anyjson)[]): *unknown*

**Parameters:**

Name | Type |
------ | ------ |
`value` | [AnyJson](../globals#anyjson) |
`index` | number |
`obj` | [AnyJson](../globals#anyjson)[] |

▪`Optional`  **thisArg**: *any*

**Returns:** *[AnyJson](../globals#anyjson) | undefined*

___

###  findIndex

▸ **findIndex**(`predicate`: function, `thisArg?`: any): *number*

*Inherited from [JsonArray](JsonArray).[findIndex](JsonArray.md#findindex)*

Returns the index of the first element in the array where predicate is true, and -1
otherwise.

**Parameters:**

▪ **predicate**: *function*

find calls predicate once for each element of the array, in ascending
order, until it finds one where predicate returns true. If such an element is found,
findIndex immediately returns that element index. Otherwise, findIndex returns -1.

▸ (`value`: [AnyJson](../globals#anyjson), `index`: number, `obj`: [AnyJson](../globals.md#anyjson)[]): *unknown*

**Parameters:**

Name | Type |
------ | ------ |
`value` | [AnyJson](../globals#anyjson) |
`index` | number |
`obj` | [AnyJson](../globals#anyjson)[] |

▪`Optional`  **thisArg**: *any*

If provided, it will be used as the this value for each invocation of
predicate. If it is not provided, undefined is used instead.

**Returns:** *number*

___

###  flat

▸ **flat**<**U**>(`this`: U[][][][][][][][], `depth`: 7): *U[]*

*Inherited from [JsonArray](JsonArray).[flat](JsonArray.md#flat)*

Returns a new array with all sub-array elements concatenated into it recursively up to the
specified depth.

**Type parameters:**

▪ **U**

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`this` | U[][][][][][][][] | - |
`depth` | 7 | The maximum recursion depth  |

**Returns:** *U[]*

▸ **flat**<**U**>(`this`: U[][][][][][][], `depth`: 6): *U[]*

*Inherited from [JsonArray](JsonArray).[flat](JsonArray.md#flat)*

Returns a new array with all sub-array elements concatenated into it recursively up to the
specified depth.

**Type parameters:**

▪ **U**

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`this` | U[][][][][][][] | - |
`depth` | 6 | The maximum recursion depth  |

**Returns:** *U[]*

▸ **flat**<**U**>(`this`: U[][][][][][], `depth`: 5): *U[]*

*Inherited from [JsonArray](JsonArray).[flat](JsonArray.md#flat)*

Returns a new array with all sub-array elements concatenated into it recursively up to the
specified depth.

**Type parameters:**

▪ **U**

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`this` | U[][][][][][] | - |
`depth` | 5 | The maximum recursion depth  |

**Returns:** *U[]*

▸ **flat**<**U**>(`this`: U[][][][][], `depth`: 4): *U[]*

*Inherited from [JsonArray](JsonArray).[flat](JsonArray.md#flat)*

Returns a new array with all sub-array elements concatenated into it recursively up to the
specified depth.

**Type parameters:**

▪ **U**

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`this` | U[][][][][] | - |
`depth` | 4 | The maximum recursion depth  |

**Returns:** *U[]*

▸ **flat**<**U**>(`this`: U[][][][], `depth`: 3): *U[]*

*Inherited from [JsonArray](JsonArray).[flat](JsonArray.md#flat)*

Returns a new array with all sub-array elements concatenated into it recursively up to the
specified depth.

**Type parameters:**

▪ **U**

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`this` | U[][][][] | - |
`depth` | 3 | The maximum recursion depth  |

**Returns:** *U[]*

▸ **flat**<**U**>(`this`: U[][][], `depth`: 2): *U[]*

*Inherited from [JsonArray](JsonArray).[flat](JsonArray.md#flat)*

Returns a new array with all sub-array elements concatenated into it recursively up to the
specified depth.

**Type parameters:**

▪ **U**

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`this` | U[][][] | - |
`depth` | 2 | The maximum recursion depth  |

**Returns:** *U[]*

▸ **flat**<**U**>(`this`: U[][], `depth?`: undefined | 1): *U[]*

*Inherited from [JsonArray](JsonArray).[flat](JsonArray.md#flat)*

Returns a new array with all sub-array elements concatenated into it recursively up to the
specified depth.

**Type parameters:**

▪ **U**

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`this` | U[][] | - |
`depth?` | undefined &#124; 1 | The maximum recursion depth  |

**Returns:** *U[]*

▸ **flat**<**U**>(`this`: U[], `depth`: 0): *U[]*

*Inherited from [JsonArray](JsonArray).[flat](JsonArray.md#flat)*

Returns a new array with all sub-array elements concatenated into it recursively up to the
specified depth.

**Type parameters:**

▪ **U**

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`this` | U[] | - |
`depth` | 0 | The maximum recursion depth  |

**Returns:** *U[]*

▸ **flat**<**U**>(`depth?`: undefined | number): *any[]*

*Inherited from [JsonArray](JsonArray).[flat](JsonArray.md#flat)*

Returns a new array with all sub-array elements concatenated into it recursively up to the
specified depth. If no depth is provided, flat method defaults to the depth of 1.

**Type parameters:**

▪ **U**

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`depth?` | undefined &#124; number | The maximum recursion depth  |

**Returns:** *any[]*

___

###  flatMap

▸ **flatMap**<**U**, **This**>(`callback`: function, `thisArg?`: This): *U[]*

*Inherited from [JsonArray](JsonArray).[flatMap](JsonArray.md#flatmap)*

Calls a defined callback function on each element of an array. Then, flattens the result into
a new array.
This is identical to a map followed by flat with depth 1.

**Type parameters:**

▪ **U**

▪ **This**

**Parameters:**

▪ **callback**: *function*

A function that accepts up to three arguments. The flatMap method calls the
callback function one time for each element in the array.

▸ (`this`: This, `value`: [AnyJson](../globals#anyjson), `index`: number, `array`: [AnyJson](../globals.md#anyjson)[]): *U | ReadonlyArray‹U›*

**Parameters:**

Name | Type |
------ | ------ |
`this` | This |
`value` | [AnyJson](../globals#anyjson) |
`index` | number |
`array` | [AnyJson](../globals#anyjson)[] |

▪`Optional`  **thisArg**: *This*

An object to which the this keyword can refer in the callback function. If
thisArg is omitted, undefined is used as the this value.

**Returns:** *U[]*

___

###  forEach

▸ **forEach**(`callbackfn`: function, `thisArg?`: any): *void*

*Inherited from [JsonArray](JsonArray).[forEach](JsonArray.md#foreach)*

Performs the specified action for each element in an array.

**Parameters:**

▪ **callbackfn**: *function*

A function that accepts up to three arguments. forEach calls the callbackfn function one time for each element in the array.

▸ (`value`: [AnyJson](../globals#anyjson), `index`: number, `array`: [AnyJson](../globals.md#anyjson)[]): *void*

**Parameters:**

Name | Type |
------ | ------ |
`value` | [AnyJson](../globals#anyjson) |
`index` | number |
`array` | [AnyJson](../globals#anyjson)[] |

▪`Optional`  **thisArg**: *any*

An object to which the this keyword can refer in the callbackfn function. If thisArg is omitted, undefined is used as the this value.

**Returns:** *void*

___

###  includes

▸ **includes**(`searchElement`: [AnyJson](../globals#anyjson), `fromIndex?`: undefined | number): *boolean*

*Inherited from [JsonArray](JsonArray).[includes](JsonArray.md#includes)*

Determines whether an array includes a certain element, returning true or false as appropriate.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`searchElement` | [AnyJson](../globals#anyjson) | The element to search for. |
`fromIndex?` | undefined &#124; number | The position in this array at which to begin searching for searchElement.  |

**Returns:** *boolean*

___

###  indexOf

▸ **indexOf**(`searchElement`: [AnyJson](../globals#anyjson), `fromIndex?`: undefined | number): *number*

*Inherited from [JsonArray](JsonArray).[indexOf](JsonArray.md#indexof)*

Returns the index of the first occurrence of a value in an array.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`searchElement` | [AnyJson](../globals#anyjson) | The value to locate in the array. |
`fromIndex?` | undefined &#124; number | The array index at which to begin the search. If fromIndex is omitted, the search starts at index 0.  |

**Returns:** *number*

___

###  join

▸ **join**(`separator?`: undefined | string): *string*

*Inherited from [JsonArray](JsonArray).[join](JsonArray.md#join)*

Adds all the elements of an array separated by the specified separator string.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`separator?` | undefined &#124; string | A string used to separate one element of an array from the next in the resulting String. If omitted, the array elements are separated with a comma.  |

**Returns:** *string*

___

###  keys

▸ **keys**(): *IterableIterator‹number›*

*Inherited from [JsonArray](JsonArray).[keys](JsonArray.md#keys)*

Returns an iterable of keys in the array

**Returns:** *IterableIterator‹number›*

___

###  lastIndexOf

▸ **lastIndexOf**(`searchElement`: [AnyJson](../globals#anyjson), `fromIndex?`: undefined | number): *number*

*Inherited from [JsonArray](JsonArray).[lastIndexOf](JsonArray.md#lastindexof)*

Returns the index of the last occurrence of a specified value in an array.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`searchElement` | [AnyJson](../globals#anyjson) | The value to locate in the array. |
`fromIndex?` | undefined &#124; number | The array index at which to begin the search. If fromIndex is omitted, the search starts at the last index in the array.  |

**Returns:** *number*

___

###  map

▸ **map**<**U**>(`callbackfn`: function, `thisArg?`: any): *U[]*

*Inherited from [JsonArray](JsonArray).[map](JsonArray.md#map)*

Calls a defined callback function on each element of an array, and returns an array that contains the results.

**Type parameters:**

▪ **U**

**Parameters:**

▪ **callbackfn**: *function*

A function that accepts up to three arguments. The map method calls the callbackfn function one time for each element in the array.

▸ (`value`: [AnyJson](../globals#anyjson), `index`: number, `array`: [AnyJson](../globals.md#anyjson)[]): *U*

**Parameters:**

Name | Type |
------ | ------ |
`value` | [AnyJson](../globals#anyjson) |
`index` | number |
`array` | [AnyJson](../globals#anyjson)[] |

▪`Optional`  **thisArg**: *any*

An object to which the this keyword can refer in the callbackfn function. If thisArg is omitted, undefined is used as the this value.

**Returns:** *U[]*

___

###  pop

▸ **pop**(): *[AnyJson](../globals#anyjson) | undefined*

*Inherited from [JsonArray](JsonArray).[pop](JsonArray.md#pop)*

Removes the last element from an array and returns it.

**Returns:** *[AnyJson](../globals#anyjson) | undefined*

___

###  push

▸ **push**(...`items`: [AnyJson](../globals#anyjson)[]): *number*

*Inherited from [JsonArray](JsonArray).[push](JsonArray.md#push)*

Appends new elements to an array, and returns the new length of the array.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`...items` | [AnyJson](../globals#anyjson)[] | New elements of the Array.  |

**Returns:** *number*

___

###  reduce

▸ **reduce**(`callbackfn`: function): *[AnyJson](../globals#anyjson)*

*Inherited from [JsonArray](JsonArray).[reduce](JsonArray.md#reduce)*

Calls the specified callback function for all the elements in an array. The return value of the callback function is the accumulated result, and is provided as an argument in the next call to the callback function.

**Parameters:**

▪ **callbackfn**: *function*

A function that accepts up to four arguments. The reduce method calls the callbackfn function one time for each element in the array.

▸ (`previousValue`: [AnyJson](../globals#anyjson), `currentValue`: [AnyJson](../globals.md#anyjson), `currentIndex`: number, `array`: [AnyJson](../globals.md#anyjson)[]): *[AnyJson](../globals.md#anyjson)*

**Parameters:**

Name | Type |
------ | ------ |
`previousValue` | [AnyJson](../globals#anyjson) |
`currentValue` | [AnyJson](../globals#anyjson) |
`currentIndex` | number |
`array` | [AnyJson](../globals#anyjson)[] |

**Returns:** *[AnyJson](../globals#anyjson)*

▸ **reduce**(`callbackfn`: function, `initialValue`: [AnyJson](../globals#anyjson)): *[AnyJson](../globals.md#anyjson)*

*Inherited from [JsonArray](JsonArray).[reduce](JsonArray.md#reduce)*

**Parameters:**

▪ **callbackfn**: *function*

▸ (`previousValue`: [AnyJson](../globals#anyjson), `currentValue`: [AnyJson](../globals.md#anyjson), `currentIndex`: number, `array`: [AnyJson](../globals.md#anyjson)[]): *[AnyJson](../globals.md#anyjson)*

**Parameters:**

Name | Type |
------ | ------ |
`previousValue` | [AnyJson](../globals#anyjson) |
`currentValue` | [AnyJson](../globals#anyjson) |
`currentIndex` | number |
`array` | [AnyJson](../globals#anyjson)[] |

▪ **initialValue**: *[AnyJson](../globals#anyjson)*

**Returns:** *[AnyJson](../globals#anyjson)*

▸ **reduce**<**U**>(`callbackfn`: function, `initialValue`: U): *U*

*Inherited from [JsonArray](JsonArray).[reduce](JsonArray.md#reduce)*

Calls the specified callback function for all the elements in an array. The return value of the callback function is the accumulated result, and is provided as an argument in the next call to the callback function.

**Type parameters:**

▪ **U**

**Parameters:**

▪ **callbackfn**: *function*

A function that accepts up to four arguments. The reduce method calls the callbackfn function one time for each element in the array.

▸ (`previousValue`: U, `currentValue`: [AnyJson](../globals#anyjson), `currentIndex`: number, `array`: [AnyJson](../globals.md#anyjson)[]): *U*

**Parameters:**

Name | Type |
------ | ------ |
`previousValue` | U |
`currentValue` | [AnyJson](../globals#anyjson) |
`currentIndex` | number |
`array` | [AnyJson](../globals#anyjson)[] |

▪ **initialValue**: *U*

If initialValue is specified, it is used as the initial value to start the accumulation. The first call to the callbackfn function provides this value as an argument instead of an array value.

**Returns:** *U*

___

###  reduceRight

▸ **reduceRight**(`callbackfn`: function): *[AnyJson](../globals#anyjson)*

*Inherited from [JsonArray](JsonArray).[reduceRight](JsonArray.md#reduceright)*

Calls the specified callback function for all the elements in an array, in descending order. The return value of the callback function is the accumulated result, and is provided as an argument in the next call to the callback function.

**Parameters:**

▪ **callbackfn**: *function*

A function that accepts up to four arguments. The reduceRight method calls the callbackfn function one time for each element in the array.

▸ (`previousValue`: [AnyJson](../globals#anyjson), `currentValue`: [AnyJson](../globals.md#anyjson), `currentIndex`: number, `array`: [AnyJson](../globals.md#anyjson)[]): *[AnyJson](../globals.md#anyjson)*

**Parameters:**

Name | Type |
------ | ------ |
`previousValue` | [AnyJson](../globals#anyjson) |
`currentValue` | [AnyJson](../globals#anyjson) |
`currentIndex` | number |
`array` | [AnyJson](../globals#anyjson)[] |

**Returns:** *[AnyJson](../globals#anyjson)*

▸ **reduceRight**(`callbackfn`: function, `initialValue`: [AnyJson](../globals#anyjson)): *[AnyJson](../globals.md#anyjson)*

*Inherited from [JsonArray](JsonArray).[reduceRight](JsonArray.md#reduceright)*

**Parameters:**

▪ **callbackfn**: *function*

▸ (`previousValue`: [AnyJson](../globals#anyjson), `currentValue`: [AnyJson](../globals.md#anyjson), `currentIndex`: number, `array`: [AnyJson](../globals.md#anyjson)[]): *[AnyJson](../globals.md#anyjson)*

**Parameters:**

Name | Type |
------ | ------ |
`previousValue` | [AnyJson](../globals#anyjson) |
`currentValue` | [AnyJson](../globals#anyjson) |
`currentIndex` | number |
`array` | [AnyJson](../globals#anyjson)[] |

▪ **initialValue**: *[AnyJson](../globals#anyjson)*

**Returns:** *[AnyJson](../globals#anyjson)*

▸ **reduceRight**<**U**>(`callbackfn`: function, `initialValue`: U): *U*

*Inherited from [JsonArray](JsonArray).[reduceRight](JsonArray.md#reduceright)*

Calls the specified callback function for all the elements in an array, in descending order. The return value of the callback function is the accumulated result, and is provided as an argument in the next call to the callback function.

**Type parameters:**

▪ **U**

**Parameters:**

▪ **callbackfn**: *function*

A function that accepts up to four arguments. The reduceRight method calls the callbackfn function one time for each element in the array.

▸ (`previousValue`: U, `currentValue`: [AnyJson](../globals#anyjson), `currentIndex`: number, `array`: [AnyJson](../globals.md#anyjson)[]): *U*

**Parameters:**

Name | Type |
------ | ------ |
`previousValue` | U |
`currentValue` | [AnyJson](../globals#anyjson) |
`currentIndex` | number |
`array` | [AnyJson](../globals#anyjson)[] |

▪ **initialValue**: *U*

If initialValue is specified, it is used as the initial value to start the accumulation. The first call to the callbackfn function provides this value as an argument instead of an array value.

**Returns:** *U*

___

###  reverse

▸ **reverse**(): *[AnyJson](../globals#anyjson)[]*

*Inherited from [JsonArray](JsonArray).[reverse](JsonArray.md#reverse)*

Reverses the elements in an Array.

**Returns:** *[AnyJson](../globals#anyjson)[]*

___

###  shift

▸ **shift**(): *[AnyJson](../globals#anyjson) | undefined*

*Inherited from [JsonArray](JsonArray).[shift](JsonArray.md#shift)*

Removes the first element from an array and returns it.

**Returns:** *[AnyJson](../globals#anyjson) | undefined*

___

###  slice

▸ **slice**(`start?`: undefined | number, `end?`: undefined | number): *[AnyJson](../globals#anyjson)[]*

*Inherited from [JsonArray](JsonArray).[slice](JsonArray.md#slice)*

Returns a section of an array.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`start?` | undefined &#124; number | The beginning of the specified portion of the array. |
`end?` | undefined &#124; number | The end of the specified portion of the array. This is exclusive of the element at the index 'end'.  |

**Returns:** *[AnyJson](../globals#anyjson)[]*

___

###  some

▸ **some**(`callbackfn`: function, `thisArg?`: any): *boolean*

*Inherited from [JsonArray](JsonArray).[some](JsonArray.md#some)*

Determines whether the specified callback function returns true for any element of an array.

**Parameters:**

▪ **callbackfn**: *function*

A function that accepts up to three arguments. The some method calls
the callbackfn function for each element in the array until the callbackfn returns a value
which is coercible to the Boolean value true, or until the end of the array.

▸ (`value`: [AnyJson](../globals#anyjson), `index`: number, `array`: [AnyJson](../globals.md#anyjson)[]): *unknown*

**Parameters:**

Name | Type |
------ | ------ |
`value` | [AnyJson](../globals#anyjson) |
`index` | number |
`array` | [AnyJson](../globals#anyjson)[] |

▪`Optional`  **thisArg**: *any*

An object to which the this keyword can refer in the callbackfn function.
If thisArg is omitted, undefined is used as the this value.

**Returns:** *boolean*

___

###  sort

▸ **sort**(`compareFn?`: undefined | function): *this*

*Inherited from [JsonArray](JsonArray).[sort](JsonArray.md#sort)*

Sorts an array.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`compareFn?` | undefined &#124; function | Function used to determine the order of the elements. It is expected to return a negative value if first argument is less than second argument, zero if they're equal and a positive value otherwise. If omitted, the elements are sorted in ascending, ASCII character order. ```ts [11,2,22,1].sort((a, b) => a - b) ```  |

**Returns:** *this*

___

###  splice

▸ **splice**(`start`: number, `deleteCount?`: undefined | number): *[AnyJson](../globals#anyjson)[]*

*Inherited from [JsonArray](JsonArray).[splice](JsonArray.md#splice)*

Removes elements from an array and, if necessary, inserts new elements in their place, returning the deleted elements.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`start` | number | The zero-based location in the array from which to start removing elements. |
`deleteCount?` | undefined &#124; number | The number of elements to remove.  |

**Returns:** *[AnyJson](../globals#anyjson)[]*

▸ **splice**(`start`: number, `deleteCount`: number, ...`items`: [AnyJson](../globals#anyjson)[]): *[AnyJson](../globals.md#anyjson)[]*

*Inherited from [JsonArray](JsonArray).[splice](JsonArray.md#splice)*

Removes elements from an array and, if necessary, inserts new elements in their place, returning the deleted elements.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`start` | number | The zero-based location in the array from which to start removing elements. |
`deleteCount` | number | The number of elements to remove. |
`...items` | [AnyJson](../globals#anyjson)[] | Elements to insert into the array in place of the deleted elements.  |

**Returns:** *[AnyJson](../globals#anyjson)[]*

___

###  toLocaleString

▸ **toLocaleString**(): *string*

*Inherited from [JsonArray](JsonArray).[toLocaleString](JsonArray.md#tolocalestring)*

Returns a string representation of an array. The elements are converted to string using their toLocalString methods.

**Returns:** *string*

___

###  toString

▸ **toString**(): *string*

*Inherited from [JsonArray](JsonArray).[toString](JsonArray.md#tostring)*

Returns a string representation of an array.

**Returns:** *string*

___

###  unshift

▸ **unshift**(...`items`: [AnyJson](../globals#anyjson)[]): *number*

*Inherited from [JsonArray](JsonArray).[unshift](JsonArray.md#unshift)*

Inserts new elements at the start of an array.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`...items` | [AnyJson](../globals#anyjson)[] | Elements to insert at the start of the Array.  |

**Returns:** *number*

___

###  values

▸ **values**(): *IterableIterator‹[AnyJson](../globals#anyjson)›*

*Inherited from [JsonArray](JsonArray).[values](JsonArray.md#values)*

Returns an iterable of values in the array

**Returns:** *IterableIterator‹[AnyJson](../globals#anyjson)›*
