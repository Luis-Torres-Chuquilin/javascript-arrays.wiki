<!-- @format -->

# sort()

By default, an array is sorted in ascending order, it mutated the original array order in the orignal value

# Compare function

The compare function can alter the sort order.
The function can return a value of positive, negative, or zero.

The values are then sorted based on t he return value.

```js
array.sort((a, b) => a - b);

a - b = postive // b sorted before value a
a - b = negative // a sorted before value b
a - b = 0 // items stay in the same order
```

# Reverse method

The reverse method reverse the order of the array
It will cahnge the original array once rever() is applied

```js
const numbers = [ 0,1,2,3]
numbers.reverse() = [ 3,2,1,0]
```

# find() and findIndex()

Returns the first elemnt or index that passes the testing function
Works:

- First matching value returned
- Both array methods use the same syntax

find():

- Returns the first element that passes the testing function.
- Not match? Returns undefined

findIndex():

- Returns the first element that passes the testing function.
- Not match? Returns -1

This method follows the same syntax as other array methods like forEach, these methods take a callback function.

```js
array.find(function (element, index, array), thisArg)
array.findIndex(function (element, index, array), thisArg)


```

If you need to return More Than One Element use filter()
