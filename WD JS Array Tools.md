# WD JS Shared Tools

This object is returned in cases where the value of the `input` argument corresponds to an array. The `type` attribute returns "array".

## Attributes

### items

Attribute that returns the length of the array.

## Methods

### item

Method that returns the value of a specific index in the array.

```js
item(index)
```

#### Arguments

`index`: Index of the matrix to be returned. When the argument is not an integer, only the entire part will be considered. When the number is negative, the search is returned from the last item in the matrix (-1 returns the last item, -2 the penultimate item ...). If the index does not exist, it returns undefined.

### inside

Method that reports the existence of a value within the array, two results can be returned, boolean or array.

```js
inside(value, indexes)
```
#### Arguments

`value`: value to be found in the array.

`indexes`: (optional) If its value is `true`, the function will return an array whose items indicate the position where the value was located in the array. Otherwise, the function will return `true` if the value was found within the array and `false` if it was not found.





