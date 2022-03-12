# WD JS Array Tools

There is no reference to the original array, that is, the object will create a copy of the array informed in the input argument to perform its manipulations.

The initial value cannot be modified by methods or attributes.

### Definitions

|Value|Description|
|:---:|:----------|
|Array|Simple list.|
|Matrix|List of lists (multidimensional array).|
|Number|Any numeric value.|
|Number¹|Integer.|
|Number²|Finite numbers.|

## Attributes

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|`sort`|Array|Getter|Returns the sorted array (ascending order).|
|`unique`|Array|Getter|Returns the array with no repeated values.|

The macro sorting occurs by groups separated by types in the following order: number time, date, text, boolean, null, dom, array, object, function, regexp, undefined and unknown (see [type](WD-JavaScript-Tools#inherited-attributes) attribute). Micro-ordering takes place within each group.


```js
let list = wd([2, 4, 1, 5, 4]);
list.sort;   /* returns [1, 2, 4, 4, 5] */
list.unique; /* returns [2, 4, 1, 5] */


let data = [
	"11:24 AM", "2020-03-10", 30, "John",
	"10:24pm", "03/09/2020", "5!", "Mary",
	"21:23:01", "11.03.2020", "40%", "Paul",
	"00:01", "07.04.1999", -30, "Lisa",
	"24:00", "07/04/1999", -30.1, "Alfred"
];

let list2 = wd(data);
list2.sort;
/* returns [
	-30.1​, -30​, "40%"​, 30​, "5!"​,
	"24:00"​, "00:01"​, "11:24 AM"​, "21:23:01"​, "10:24pm"​,
	"07/04/1999"​, "07.04.1999"​, "2020-03-10"​, "03/09/2020"​, "11.03.2020"​,
	"Alfred"​, "John"​, "Lisa"​, "Mary"​, "Paul"
]
*/
```

## Methods

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|[add](#add)|Array|Function|Append items to the array.|
|[cell](#cell)|Array|Function|Gets a list of values contained in a matrix from their addresses.|
|[check](#check)|Boolean|Function|Checks if all values provided as an argument are present in the array.|
|[count](#count)|Number¹|Function|Indicates the number of times a value appears in the array.|
|[data](#data)|Object|Function|Displays statistical data about the values contained in the matrix.|
|[del](#del)|Array|Function|Remove items from array.|
|[item](#item)|Number¹|Function|Returns the specified item or array length.|
|[rpl](#rpl)|Array|Function|Replaces items in the array.|
|[search](#search)|Array|Function|Finds the indices of the entered value.|
|[tgl](#tgl)|Array|Function|Toggles the existence of items in the array.|

### add

```js
wd(array).add(item, ...)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`item`|Any|Yes|Values to be added.|


```js
let a = wd([1,2,1,2,3]);
a.add(100);   /* returns [1,2,1,2,3,100] */
a.add(20,10); /* returns [1,2,1,2,3,20,10] */
```

### cell

```js
wd(matrix).cell(address, ...)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`address`|Any|Yes|Matrix addresses.|

Addresses are formed by **integers** that represent rows and columns separated by the character `:`. Row or column boundaries are defined by the `"-"` character. The address has the following configuration:

```js
"[start row]-[end row]:[start column]-[end column]"
```

The table below shows example addresses:

```js
let matrix = [
/*	 col0, col1, col2, col3, col4 */
	["00", "01", "02", "03", "04"], /* row0 */
	["10", "11", "12", "13", "14"], /* row1 */
	["20", "21", "22", "23", "24"], /* row2 */
	["30", "31", "32", "33", "34"], /* row3 */
];
```

|Address|Description|Result|
|:-----:|:----------|:----:|
|`"2:"`|Returns the entire row.|`["20","21","22","23","24"]`|
|`":2"`|Returns the entire column.|`["02","12","22","32"]]`|
|`"1-2:"`|Returns items from one row to another.|`["10","11","12","13","14","20","21","22","23","24"]`|
|`":1-2"`|Returns items from one column to another.|`["01","02","11","12","21","22","31","32"]`|
|`"1-2:1-2"`|Returns items from one row to another bounded by columns.|`["11","12","21","22"]`|
|`"1:2"`|Returns a specific address.|`["12"]`|
|`"2-:"`|Returns items from a given row.|`["20","21","22","23","24","30","31","32","33","34"]`|
|`"-2:"`|Returns items up to a given row.|`["00","01","02,"03","04","10","11","12","13","14","20","21","22","23","24"]`|
|`":2-"`|Returns items from a given column.|`["2","03","04","12","13","14","22","23","24","32","33","34"]`|
|`":-2`|Returns items up to a given column.|`["00","01","02","10","11","12","20","21","22","30","31","32"]`|

```js
let a = wd(matrix);
a.cell("0:1-2");          /* returns ["01","02"] */
a.cell("0:1-2", "3:0-2"); /* returns ["01","02","30","31","32"] */
```

### check

```js
wd(array).check(item, ...)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`item`|Any|Yes|Values to be checked.|


```js
let a = wd([1,2,1,2,3]);
a.check(2,1); /* returns true */
a.check(-2);  /* returns false */
```

### count

```js
wd(array).count(value)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`value`|Any|No|Value to be found and quantified in the array.|


```js
let a = wd([1,2,1,2,3]);
a.count(2); /* returns 2 */
a.count(5); /* returns 0 */
```

### data

```js
wd(matrix).data(x, y)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`x`|Number²/String|Yes|Indicates the line that will be treated as the x-axis.|
|`y`|Number²|Perhaps|Indicates the line that will be treated as the y-axis.|

The returned value is an object containing attributes and a method whose values return statistical data. There are information that depend only on the `x` argument and others that also depend on the `y` argument.

#### Simple Statistical Data (x only)

|Name|Returns|Type|Description|
|:--:|:-----:|:--:|:----------|
|`sum`|Number|Getter|Returns the sum of values.|
|`min`|Number|Getter|Returns the smallest value.|
|`max`|Number|Getter|Returns the largest value.|
|`avg`|Number|Getter|Returns the average of values.|
|`med`|Number|Getter|Returns the median of values.|
|`geo`|Number|Getter|Returns the geometric mean of the values.|
|`harm`|Number|Getter|Returns the harmonic mean of the values.|
|`dev`|Number|Function|Returns the standard deviation of the above information.|

```js
let matrix = [
	[0, 1, 2, 3, 4, 5],
	[0, 2, 4, 6, 8, 10],
	["a", "b", "b", "c", "c", "c"],
	[4, 3, 6, 9, 5, 3]
];

let a = wd(matrix);
a.data(0).sum;  /* return 15 */
a.data(1).sum;  /* return 30 */
a.data(0).min;  /* return 0 */
a.data(0).max;  /* return 5 */
a.data(0).avg;  /* return 2.5 */
a.data(0).med;  /* return 2.5 */
a.data(0).geo;  /* return 2.605171084697352 */
a.data(0).harm; /* return 2.18978102189781 */
a.data(0).dev("med"); /* return 1.707825127659933 */
a.data(0).dev("geo"); /* return 1.711060379917402 */
```

The `dev` method has a mandatory argument (`String`) that must inform the parameter to calculate the standard deviation. This parameter is the attribute name. For example, to obtain the standard deviation of the arithmetic mean, the name of the respective attribute (`"avg"`) must be used as an argument.

#### Complex Statistical Data (x and y)

|Name|Returns|Type|Description|
|:--:|:-----:|:--:|:----------|
|`cmp`|Object|Getter|Compares values returning information about them.|
|`rlin`|Object|Getter|Returns the linear regression of the data.|
|`rexp`|Object|Getter|Returns the exponential regression of the data.|
|`rgeo`|Object|Getter|Returns the geometric regression of the data.|
|`rsum`|Object|Getter|Returns the sum of the heights of the formed lines.|
|`ravg`|Object|Getter|Returns the average of the sum of the heights of the formed lines.|

Except for the `cmp` attribute, which accepts Strings as an `x` argument, the other attributes only accept finite values (numbers other than infinity). If an error occurs in the elaboration of the information, `null` will be returned.

For the information obtained in `rsum` and `ravg`, it is considered that the data pair x-y are connected by a straight line.

The `cmp` attribute will return an object whose attributes will correspond to the elements of the `x` axis. The values of each element will also be an object containing the following information:

|Name|Returns|Type|Description|
|:--:|:-----:|:--:|:----------|
|`occ`|Number|Getter|Occurrence number of the element.|
|`amt`|Number¹|Getter|Total amount of element.|
|`avg`|Number|Getter|Element average (`amt/occ`).|
|`per`|Number|Getter|Percentage of the element in relation to the group.|

```js
a.data(2,3).cmp;
/*
x = ["a", "b", "b", "c", "c", "c"]
y = [4, 3, 6, 9, 5, 3]

Returns {
	a: {amt: 4, occ: 1, avg: 4, per: 0.13333333333333333},
	b: {amt: 9, occ: 2, avg: 4.5, per: 0.3},
	c: {amt: 17, occ: 3, avg: 5.666666666666667, per: 0.5666666666666667}
}
*/
```

The other data return the following information in object form:

|Name|Returns|Type|Description|
|:--:|:-----:|:--:|:----------|
|`a`|Number|Getter|Value of the constant `a`.|
|`b`|Number|Getter|Value of constant `b`.|
|`d`|Number|Getter|Standard deviation value.|
|`e`|String|Getter|Representation of the function.|
|`f`|Number|Function|Mathematical function in JS.|
|`m`|String|Getter|Mathematical representation.|


```js
a.data(0,1).rlin;
/*
x = [0, 1, 2, 3, 4, 5]
y = [0, 2, 4, 6, 8, 10]

Returns {
	a: 2,
	b: 0,
	d: 0,
	e: "y = (a)x+(b)",
	f: ƒ(x),
	m: "y = (2.00)x+(0)"
}
*/
a.data(0,1).rexp;
/*
Returns {
	a: 1.6112956831566838,
	b: 0.3912023005428148,
	d: 0.9680381634881012,
	e: "y = (a)ℯ^(bx)",
	f: ƒ(x),
	m: "y = (1.61)ℯ^(0.39x) ± 0.97"
}
*/
a.data(0,1).rsum;
/*
Returns {
	a: 0,
	​b: 25,
	​d: 0,
	​e: "ΣyΔx ≈ b",
	​f: ƒ(x),
	​m: "ΣyΔx ≈ 25.0"
}
*/
```

### del

```js
wd(array).del(item, ...)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`item`|Any|Yes|Values to be removed.|

```js
let a = wd([1,2,1,2,3]);
a.del(2);   /* returns [1,1,3] */
a.del(2,1); /* returns [3] */
```

### item

```js
wd(array).item(index)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`index`|Number¹|No|Index value to be displayed.|

- If the argument is not specified, it will return the length of the array;
- If the item does not exist, the behavior will be the default;
- Negative values for the index return items in descending order.


```js
let a = wd([1,2,1,2,3]);
a.item(2);  /* returns 1 */
a.item(-2); /* returns 2 */
a.item();   /* returns 5 (length) */
a.item(9);  /* returns default value (undefined) */
```

### rpl

```js
wd(array).rpl(item, value)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`item`|Any|Yes|Value to find and replace.|
|`value`|Any|No|Substitute value.|

```js
let a = wd([1,2,1,2,3]);
a.rpl(2,9);  /* returns [1,9,1,9,3] */
a.rpl(7);    /* returns [1,2,1,2,3] */
```

### search

```js
wd(array).search(value)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`value`|Any|Yes|Value to find in the array.|

If the item is not found, returns null.

```js
let a = wd([1,2,1,2,3]);
a.search(2);  /* returns [1,3] */
a.search(-2); /* returns null */
```

### tgl

```js
wd(array).tgl(item, ...)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`item`|Any|Yes|Values to be toggled.|


- If the item does not exist, it is added to the array;
- If the item exists, it is removed from the array.

```js
let a = wd([1,2,1,2,3]);
a.tgl(5,4); /* returns [1,2,1,2,3,5,4] */
a.tgl(1);   /* returns [2,2,3] */
a.tgl(1,5); /* returns [2,2,3,5] */
```
