<!-- @format -->

# Push and pop data

Both of these array methods manipulate the length and contents of an array by adding or removing data to and from the end of an array

Add Content to the End of an Array

```js
const sports = ["baseball", "basketball", "soccer"];
sports.push("footbal"); //["baseball", "basketball", "soccer" , "footbal"];

sports.pop("footbal"); //["baseball", "basketball", "soccer"];
```

## push

Returns length propery of the newly changed array

## pop

Returns the element removed from the end of the array

# unshift and shift

Both of these array methods manipulate the length and contents of an array by adding or removing data to and from the beginning of an array.

```js
const sports = ["baseball", "basketball", "soccer"];
sports.unshift("footbal"); //["footbal", "baseball", "basketball", "soccer"];

sports.shift("footbal"); //["baseball", "basketball", "soccer"];
```

## unshift

Returns length propery of the newly changed array

## shift

Returns element removed from the beginning of the array
