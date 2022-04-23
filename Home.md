<!-- @format -->

This Wiki is created with the purpose of giving an overview of arrays and their use in different cases.

# Array

Let see the next example

```js
const petNames = ["heid", "Chewy", "Buster", "Joey"];
```

The contents of and array can be anything:

- numbers
- boolean
- objects

Our Array already contains several objects. Each object represent one of my pets and information specific to them.

## Arrays Are Zero Based

Arrays are zero bases, it means that their index start with the position 0 or the index position of the first elemnt of the array starts with zero.

# Arrays: Properties and Methods

- filter()
- sort()
- lengh
- forEach()
- sort()
- reverse()
- find() and fiindIndex()
- include()
- every() and some()
- push() and pop()
- shift() and unshift()
- etc.

## array.length

Return the number of items in an array

```js
const animals = ["dog", "cat", "bird"];

animals.length; // 3
```

## Direct Assignment

It's when you assign data to a specific index position within an array.
It will override any existing data in that position.

it does not shift existing data in the array, it will completely overwrite it.

```js
animals[1] = "parrot";
```

## Iterating throw arrays - For Loop

We use foor loop to iterate over each item throw an array.

### for loop

This can get a bit verbose

```js
const countries = ["Peru", "Chile", "Australia"];

for (var i; i < countries.length; i++) {
  console.log(countries[i]);
}
```

### forEach

forEach method excetues a function foreach element within an array.
It does not mutated the original array, keeping it unmutable, it wont change.

The function executed on each element in the array is a callback function

```js
function(currentValue, index, array)
```

it accept other parameter

```js
array.forEach(function(currentValue, index, array), thisArg)
```

And example

```js
const countries = ["Peru", "Chile", "Australia"];

countries.forEach((element) => console.log(element));
```
