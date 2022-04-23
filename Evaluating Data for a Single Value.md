<!-- @format -->

# includes method

Returns a boolean to indicate if an array includes a specific value

- value is case sensitive
  Syntax:

```js
array.includes(value, fromIndex);

const countries = ["Peru", "Canada", "USA"];
countries.includes("Peru"); // true
```

# Some and Every

- Does the array contain some element that pass the test?
- Does every element in the array pass the test?

Returns booleans based on a test function.

```js
array.some(function (element, index, array) {}, thisArg);
array.every(function (element, index, array) {}, thisArg);

const temps = [90, 85, 84, 77, 54];
const some = temps.some((element) => element < 90); // true
const every = temps.every((element) => element > 100); // false

countries.includes("Peru"); // true
```
