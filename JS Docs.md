# JavaScript Library Technical Documentation

This documentation describes the functions, objects, variables, and internal constants of the JavaScript library, which the user does not have access to, for maintenance purposes.

- [Constants](#constants)
- [Variables](#variables)
- [Functions](#functions)
- [Objects](#objects)

## Constants

### wd_counter_control

Object that controls the number of procedures in execution.

|Key|Type|Description|
|:-:|:--:|:----------|
|load|Integer|Integer that records the number of uploads in progress.|
|repeat|Integer|Integer that records the number of retries in progress.|

### wd_js_css

Object containing the CSS styling used by the library.

### wd_key_time_range

Integer representing the time interval (milliseconds) to perform an action after keyboard event (oninput, onkeyup...).

### wd_modal_control

Object that controls the modal window and the progress bar opened during file requests and readings. It has the following **methods**:

|Method|Argument|Description|
|:----:|:-------|:----------|
|start|-|Records the start of the procedure and displays the modal window if hidden.|
|progress|Receives the progress bar value (from zero to one).|Updates the progress bar value.|
|end|-|Logs the end of the procedure and hides the modal window if it is the last procedure.|

### wd_signal_control

Object that controls the display of message boxes.

It has the _open_ method that has the function of rendering a message box:

```js
wd_signal_control.open(message, title)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|message|Any|No|Message content.|
|title|Any|Yes|Message title.|

### wd_version

String that records the library version.

<!----------------------------------------------------------------------------->

## Variables

### wd_device_controller

String that registers the device type (desktop/mobile).

<!----------------------------------------------------------------------------->

## Functions

### changeProcedures

```js
changeProcedures(ev)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|ev|Event|No|Object type of the event that calls the trigger.|

Trigger for form change events (no effect as of version 4).

### clickProcedures

```js
clickProcedures(ev)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|ev|Event|No|Object type of the event that calls the trigger.|

Trigger for click events.


### data_wdChart

```js
data_wdChart(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-chart` attribute.

### data_wdClick

```js
data_wdClick(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-click` attribute.

### data_wdCss

```js
data_wdCss(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-css` attribute.

### data_wdData

```js
data_wdData(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-data` attribute.

### data_wdDevice

```js
data_wdDevice(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-device` attribute.

### data_wdEdit

```js
data_wdEdit(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-edit` attribute.

### data_wdFilter

```js
data_wdFilter(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-filter` attribute.

### data_wdFull

```js
data_wdFull(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-full` attribute.

### data_wdLang

```js
data_wdLang(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-lang` attribute.

### data_wdLoad

```js
data_wdLoad(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-load` attribute.

### data_wdMask

```js
data_wdMask(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-mask` attribute.

### data_wdNav

```js
data_wdNav(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-nav` attribute.

### data_wdOutput

```js
data_wdOutput(e, load)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|
|load|Boolean|No||

Controls the tool linked to the `data-wd-output` attribute.

### data_wdPage

```js
data_wdPage(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-page` attribute.

### data_wdRepeat

```js
data_wdRepeat(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-repeat` attribute.

### data_wdSend

```js
data_wdSend(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-send` attribute.

### data_wdSet

```js
data_wdSet(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-set` attribute.

### data_wdShared

```js
data_wdShared(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-shared` attribute.

### data_wdSlide

```js
data_wdSlide(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-slide` attribute.

### data_wdSort

```js
data_wdSort(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-sort` attribute.

### data_wdTsort

```js
data_wdTsort(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-tsort` attribute.

### data_wdUrl

```js
data_wdUrl(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-url` attribute.

### data_wdVform

```js
data_wdVform(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Controls the tool linked to the `data-wd-vform` attribute.

### focusoutProcedures

```js
focusoutProcedures(ev)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|ev|Event|No|Object type of the event that calls the trigger.|

Trigger for loss of focus events on forms.

### hashProcedures

```js
hashProcedures(ev)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|ev|Event|No|Object type of the event that calls the trigger.|

Trigger for change of anchor events (#).

### inputProcedures

```js
inputProcedures(ev, relay)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|ev|Event|No|Object type of the event that calls the trigger.|
|relay|Boolean|Yes|informs about the need to call itself after a time interval (see [wd_key_time_range](#wd_key_time_range)).|

Trigger for events to change the value of editable forms and contents.

### keyboardProcedures

```js
keyboardProcedures(ev, relay)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|ev|Event|No|Object type of the event that calls the trigger.|
|relay|Boolean|Yes|informs about the need to call itself after a time interval (see [wd_key_time_range](#wd_key_time_range)).

Trigger for keyboard events (no effect as of version 4).

### loadingProcedures

```js
loadingProcedures()
```

Trigger for events that require loading or retrying.

They control the execution of these actions so that they occur in chronological order without harming the sequence of events and avoiding unnecessary repetition of checks and other procedures after this phase.


### loadProcedures

```js
loadProcedures(ev)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|ev|Event|No|Object type of the event that calls the trigger.|

Trigger for document loading events, preparing and starting the library.

### navLink

```js
navLink(e)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that has the specific dataset attribute.|

Function to control the HTML `<nav>` element.

### organizationProcedures

```js
organizationProcedures()
```

Trigger for events that occur after loading content into the document, including the document itself.

### scalingProcedures

```js
scalingProcedures(ev)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|ev|Event|No|Object type of the event that calls the trigger.|

Trigger for events where there is screen size resizing.

### settingProcedures

```js
settingProcedures(e, attr)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|HTML|No|HTML element that had the attribute changed.|
|attr|String|No|Modified dataset attribute key.|

Trigger for events where there is a change in the HTML dataset attribute when used by the library tools.


### wd_apply_getters

```js
wd_apply_getters(obj, args)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|obj|Object|No|The instance of a [WDmain](#wdmain) object or inherited from it.|
|args|Array|No|Array with object keys (_string_) defined as getter.|

The function applies the object's _getters_ keys to a given value so that multiple tools are applied in sequence to manipulate the initial value in different ways in a single call.

Returns the value after all manipulations that were possible to perform.

### wd_array_add

```js
wd_array_add(array, values)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|array|Array|No|Original array to be manipulated.|
|values|Array|No|List containing the values to be added to the informed array.|

Adds items to an array from a list of values and returns the returns.

### wd_array_cells

```js
wd_array_cells(matrix, values)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|matrix|Array|No|Multidimensional array of type row:column.|
|values|Array|No|Array containing addresses of type _row:column_ (_String_) that represent the range to be captured.|

Captures values in a multidimensional array from their addresses and returns a list containing the specified cells.

### wd_array_check

```js
wd_array_check(array, values)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|array|Array|No|Array to be checked.|
|values|Array|No|Array with the values to be compared.|

Compares values between two lists and returns true if all items in a list are present in the list to be checked. Otherwise, it returns false.

### wd_array_count

```js
wd_array_count(array, value)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|array|Array|No|Array to be checked.|
|value|Any|No|Value to be verified.|

Checks and returns the number of times a given value appears in the array.

### wd_array_csv

```js
wd_array_csv(array)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|array|Array|No|A multidimensional array of type row x column.|

Transforms the multidimensional array into a table (_string_) of type CSV with columns separated by tabs and rows by line breaks.

### wd_array_del

```js
wd_array_del(array, values)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|array|Array|No|Array to be checked.|
|values|Array|No|List with the values to be removed from the array.|

Compares and removes array items from a list and returns it.

### wd_array_item

```js
wd_array_item(array, i)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|array|Array|No|Array to be checked.|
|i|Number|No|Index of the value to return.|

Number representing the index of the array with the value to be returned. If a finite number is not informed, the number of items in the array will be returned. If a negative number is provided, the reference will be made in reverse order (-1 represents the last item, -2 the second to last...).


### wd_array_rpl

```js
wd_array_rpl(array, item, value)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|array|Array|No|Array to be checked.|
|item|Any|No|Item to be replaced.|
|value|Any|No|Replacement item.|

Replaces array items with a new value and returns it.

### wd_array_search

```js
wd_array_search(array, value)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|array|Array|No|Array to be checked.|
|value|Any|No|Value to find.|

Returns a list of all indexes whose specified value was found, if not found, returns null.

### wd_array_sort

```js
wd_array_sort(array)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|array|Array|No|Array to be sorted.|

Sorts the array items and returns it.

### wd_array_tgl

```js
wd_array_tgl(array, values)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|array|Array|No|Array to be checked.|
|values|Array|No|List of items to toggle.|

Toggles the existence of the specified items in the array by returning it.

### wd_array_unique

```js
wd_array_unique(array)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|array|Array|No|Array to be checked.|

Removes repeated items from the array.

### wd_bytes

```js
wd_bytes(value)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|value|Number|No|Number of bytes.|

Returns the value in byte naming (_TB_, _GB_, _MB_, _kB_, _B_) (_String_).

### wd_coord_adjust

```js
wd_coord_adjust(x, y, z)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x|Array|No|List with coordinates in x.|
|y|Array|Yes|List with coordinates in y.|
|z|Array|Yes|List with coordinates in z.|

Returns an object with keys:

- _x_: list of numerical values in x;
- _y_: list of numeric values in y, if any, or null;
- _z_: list of numeric values in z, if any, or null; and
- _lenght_: indicates the number of numerical values in each list, if greater than zero.

To form a coordinate (_x_, _y_, _z_), all indexes of the lists must be finite numerical values. If any index does not fit the requirement, it will not form a coordinate.

It will return null if a coordinate has not been formed (_length_ equal to zero).

```js
wd_coord_adjust([10, 20, 30], ["a", 1, 2]);
/* returns {x: [20, 30], y: [1, 2], z: null, length: 2} */
```

### wd_coord_avg

```js
wd_coord_avg(x)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x|Array|No|List of finite numeric values.|

Returns the average of the values, or null if there are no finite numbers.

### wd_coord_compare

```js
wd_coord_compare(x, y, list)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x|Array|No|List of identifiers (_String_).|
|y|Array|No|List of finite numbers representing identifiers.|
|list|Boolean|Yes|Defines the return type: list (`true`) or object (default).|

Groups and analyzes data from a list, returning an object (or a list) containing statistical information about the data, or null if there is inadequate information.

The returned information has the following characteristics:

|Key|Description|
|:-:|:----------|
|amt|Informs the number of items.|
|occ|Reports the number of occurrences of the item.|
|avg|Reports the average of the item.|
|per|Informs the percentage of the item.|
|sum|Total number of items (only if list argument is true).|


```js
let x = ["A", "B", "C", "B"];
let y = [1, 3, 5, 3];
wd_coord_compare(x, y);
/* returns {
	A: {amt:1, occ:1, avg:1, per:0.08333333333333333},
	B: {amt:6, occ:2, avg:3, per:0.5},
	C: {amt:5, occ:1, avg:5, per:0.4166666666666667}
} */

wd_coord_compare(x, y, true);
/* returns {
	sum: 12,
	x:   ["A", "B", "C"],
	amt: [1, 6, 5],
	avg: [1, 3, 5],
	occ: [1, 2, 1],
	per: [0.08333333333333333, 0.5, 0.4166666666666667]
} */
```

### wd_coord_continuous

```js
wd_coord_continuous(xcoord, func, delta)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|xcoord|Array|No|List of values for the x-axis.|
|func|Function|No|Function that defines the y axis.|
|delta|Number|Yes|Increment in _x_.|

Defines a data set (_x_, _y_) from a list (_x_), a function (_y_) and an increment (_delta_), returning an object containing the data set, or null in case of inadequate information.

```js
function two(x) {return 2*x;}

let x = [1, 2, 3];

wd_coord_continuous(x, two);
/* returns {
	x: [1, 1.6666666666666665, 2.333333333333333, 2.9999999999999996, 3],
	y: [2, 3.333333333333333,  4.666666666666666, 5.999999999999999,  6]
}

delta = (max - min)/lenght = (3 - 1)/3 = 0.666666666...
*/

wd_coord_continuous(x, two, 0.5));
/* returns {
	x: [1, 1.5, 2, 2.5, 3],
	y: [2, 3,   4, 5,   6]
} */
```


### wd_coord_deviation

```js
wd_coord_deviation(x, ref)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x|Array|No|List of data to be analyzed.|
|ref|Array/Number|No|Reference to analyze the deviation.|

Returns the standard deviation (Number) from a set of data (_x_, _y_) or a reference value, or null in case of inadequate information.

```js
wd_coord_deviation([1, 2, 3], 2); //returns 0.816496580927726

wd_coord_deviation([1, 2, 3], [1.2, 2.3, 2.9]); //returns 0.2160246899469286
```

### wd_coord_harm

```js
wd_coord_harm(x)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x|Array|No|Data set to be analyzed.|

Returns the harmonic mean (Number) of the data set, or null in case of inadequate information.

### wd_coord_least_squares

```js
wd_coord_least_squares(x, y)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x|Array|No|X-axis data set.|
|y|Array|No|Y-axis data set.|

Applies the method of least squares (linear fit) to a set of data (_x_, _y_) and returns an object containing the constants _a_ and _b_ of the line _y = ax + b_, or null in case of inadequate information.

### wd_coord_limits

```js
wd_coord_limits(x)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x|Array|No|Data set to be analyzed.|

Analyzes the dataset and returns an object containing information about the largest (_max_ key) and smallest (_min_ key) value of the set, or null in case of inadequate information.

```js
wd_coord_limits([1, 2, 3]); //returns {min: 1, max: 3}
```

### wd_coord_med

```js
wd_coord_med(x)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x|Array|No|Data set to be analyzed.|

Parses a set of data and returns (Number) the median of the set, or null in case of inadequate information.

### wd_coord_product

```js
wd_coord_product(x, nx)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x|Array|No|Data set to be analyzed.|
|nx|Number|No|Power exponent.|

Analyzes the data set and returns (Number) the product of the items in the set applying the indicated power to each element, or null in case of inadequate information.

```js
wd_coord_product([1, 2, 3], 1);
/* returns {
	value: 6, // 1¹ * 2¹ * 3¹
	lenght: 3
} */

wd_coord_product([1, 2, 3], 2);
/* returns {
	value: 36, // 1² * 2² * 3²
	lenght: 3
} */
```

### wd_coord_ravg

```js
wd_coord_ravg(x, y);
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x|Array|No|Data set in x.|
|y|Array|No|Data set in y.|

Calculate the sum of the array area (_x_,_y_) divided by the array size in _x_ (average value of the data set areas). Returns null in case of unsuitable data existence. On success, it returns an object with the following keys:

|Key|Description|
|:-:|:----------|
|a|Value of constant _a_ (zero, not applicable).|
|b|value of constant _b_ (average value of the data set areas).|
|d|Standard deviation (zero, not applicable).|
|e|String of the mathematical representation.|
|f|JavaScript representation of the function (it just returns the value of _b_).|
|m|String of mathematical representation with numerical values found.|

```js
wd_coord_ravg([1,2,3], [4,5,6]);
/* returns
{
	a: 0,
	b: 5, // wd_coord_rsum([1,2,3], [4,5,6])/(3-1)
	d: 0,
	e: "(ΣyΔx)/Δx ≈ b",
	f: function(x) {return this.b;},
	m: "(ΣyΔx)/Δx ≈ 5.00"
}
*/
```

### wd_coord_rexp

```js
wd_coord_rexp(x, y)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x|Array|No|Data set in x.|
|y|Array|No|Data set in y.|

Performs exponential regression on the dataset. Returns null in case of unsuitable data existence. On success, it returns an object with the following keys:

|Key|Description|
|:-:|:----------|
|a|Value of constant _a_.|
|b|value of constant _b_.|
|d|Standard deviation.|
|e|String of the mathematical representation.|
|f|JavaScript representation of the function.|
|m|String of mathematical representation with numerical values found.|

```js
wd_coord_rexp([1,2,3], [4,5,6]);
/* returns
{
	a: 3.288282765773958,
	b: 0.20273255405408244,
	d: 0.048270111219645584,
	e: "y = (a)ℯ^(bx)",
	f: function(x) {return this.a * Math.exp(this.b*x);},
	m: "y = (3.29)ℯ^(0.20x) ± 0.05"
}
*/
```

### wd_coord_rgeo

```js
wd_coord_rgeo(x, y)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x|Array|No|Data set in x.|
|y|Array|No|Data set in y.|

Performs geometric regression on the data set. Returns null if there is inadequate data. On success, it returns an object with the following keys:

|Key|Description|
|:-:|:----------|
|a|Value of constant _a_.|
|b|value of constant _b_.|
|d|Standard deviation.|
|e|String of the mathematical representation.|
|f|JavaScript representation of the function.|
|m|String of mathematical representation with numerical values found.|

```js
wd_coord_rgeo([1,2,3], [4,5,6]);
/* returns
{
	a: 3.968682140490693,
	b: 0.3639938835663523,
	d: 0.07953700027750646,
	e: "y = (a)x^(b)",
	f: function(x) {return this.a*Math.pow(x, this.b);},
	m: "y = (3.97)x^(0.36) ± 0.08"
}
*/
```

### wd_coord_rlin

```js
wd_coord_rlin(x, y)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x|Array|No|Data set in x.|
|y|Array|No|Data set in y.|

Performs linear regression on the data set. Returns null if there is inadequate data. On success, it returns an object with the following keys:

|Key|Description|
|:-:|:----------|
|a|Value of constant _a_.|
|b|value of constant _b_.|
|d|Standard deviation.|
|e|String of the mathematical representation.|
|f|JavaScript representation of the function.|
|m|String of mathematical representation with numerical values found.|


```js
wd_coord_rlin([1,2,3], [4,5,6]);
/* returns
{
	a: 1,
	b: 3,
	d: 0,
	e: "y = (a)x+(b)",
	f: function(x) {return this.a * x + this.b;},
	m: "y = (1.00)x+(3.00)"
}
*/
```

### wd_coord_rmath

```js
wd_coord_rmath(e, a, b, d)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|e|String|No|Mathematical representation of the function.|
|a|Number|No|Value of constant _a_.|
|b|Number|No|Value of constant _b_.|
|d|Number|No|Standard deviation value.|

Returns a string with the mathematical representation of the function with its numerical data, replacing the constants _a_, _b_ and standard deviation. If the standard deviation is zero, it will not be displayed.

```js
let e = "y = a + b";

wd_coord_rmath(e, 1, 3, 0); //returns y = 1.00 + 3.00

wd_coord_rmath(e, 1, 3, 2); //returns y = 1.00 + 3.00 ± 2.00
```


### wd_coord_rsum

```js
wd_coord_rsum(x, y)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x|Array|No|Data set in x.|
|y|Array|No|Data set in y.|

Calculates the sum of the areas of each data set. Returns null if there is inadequate data. On success, it returns an object with the following keys:

|Key|Description|
|:-:|:----------|
|a|Value of constant _a_ (zero, not applicable).|
|b|value of constant _b_ (value of the data set areas).|
|d|Standard deviation (zero, not applicable).|
|e|String of the mathematical representation.|
|f|JavaScript representation of the function (it just returns the value of _b_).|
|m|String of mathematical representation with numerical values found.|

```js
wd_coord_ravg([1,2,3], [4,5,6]);
/* returns
{
	a: 0,
	b: 10, // (4+5)*(2-1)/2+(5+6)*(3-2)/2
	d: 0,
	e: "ΣyΔx ≈ b",
	f: function(x) {return [4,5,6][x];}, //Simplified view. Returns a projection of the set (x,y)
	m: "ΣyΔx ≈ 10.0"
}
*/
```

### wd_coord_setter

```js
wd_coord_setter(x, f)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x|Array|No||
|f|Function|No||

```js
function two(x) {return 2*x;}

let x = [1, 2, 3];

wd_coord_setter(x, two); // returns [2, 4, 6]
```

### wd_coord_sum

```js
wd_coord_sum(x, nx, y, ny, z, nz)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x|Number|No||
|nx|Number|No||
|y|Number|Yes||
|ny|Number|Yes||
|z|Number|Yes||
|nz|Number|Yes||


```js
wd_coord_sum([1, 2, 3], 2);
/* returns {
	value: 14, //1² + 2² + 3²
	length: 3
} */
wd_coord_sum([1, 2, 3], 2, [4, 5, 6], 3);
/* returns {
	value: 2508, //(1² * 4³) + (2² * 5³) + (3² * 6³)
	length: 3
} */
wd_coord_sum([1, 2, 3], 2, [4, 5, 6], 3, [7, 8, 9], 1);
/* returns {
	value: 21944, //(1² * 4³ * 7¹) + (2² * 5³ * 8¹) + (3² * 6³ * 9¹)
	length: 3
} */
```

### wd_copy

```js
wd_copy(value)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|value||No||



### wd_csv_array

```js
wd_csv_array(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input||No||



### wd_date_days

```js
wd_date_days(y, m, d)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|y||No||
|m||No||
|d||No||



### wd_date_format

```js
wd_date_format(obj, char)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|obj||No||
|char||No||



### wd_date_iso

```js
wd_date_iso(value)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|value||No||



### wd_date_locale

```js
wd_date_locale(obj, value)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|obj||No||
|value||No||



### wd_date_size

```js
wd_date_size(m, y)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|m||No||
|y||No||



### wd_date_week

```js
wd_date_week(days, today)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|days||No||
|today||No||



### wd_date_working

```js
wd_date_working(y, ref)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|y||No||
|ref||No||



### wd_decimal

```js
wd_decimal(value)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|value||No||



### wd_dom

```js
wd_dom(val)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|val||No||



### wd_dom_run

```js
wd_dom_run(method)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|method||No||



### wd_finite

```js
wd_finite(n)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|n||No||



### wd_get_device

```js
wd_get_device()
```

### wd_html_append

```js
wd_html_append(base, html, overlap)
```


### wd_html_bros_index

```js
wd_html_bros_index(elem)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||



### wd_html_chart

```js
wd_html_chart(elem, data, title, xlabel, ylabel)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||
|data||No||
|title||No||
|xlabel||No||
|ylabel||No||



### wd_html_class

```js
wd_html_class(elem, value)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||
|value||No||

### wd_html_clone

```js
wd_html_clone(elem)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||


### wd_html_css

```js
wd_html_css(elem, obj)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||
|obj||No||



### wd_html_data

```js
wd_html_data(elem, obj)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||
|obj||No||



### wd_html_dataset_value

```js
wd_html_dataset_value(elem, attr)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||
|attr||No||



### wd_html_dform

```js
wd_html_dform(list, get)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|list||No||
|get||No||



### wd_html_filter

```js
wd_html_filter(elem, search, chars)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||
|search||No||
|chars||No||



### wd_html_full

```js
wd_html_full(elem, exit)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||
|exit||No||



### wd_html_handler

```js
wd_html_handler(elem, events, remove)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||
|events||No||
|remove||No||



### wd_html_info

```js
wd_html_info(elem)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||

### wd_html_jump

```js
wd_html_jump(elem, parent)
```
|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem|HTML|No|Element to be transported.|
|parent|Array|No|List of containers that will take turns receiving the element.|

```html
<div id="box1">
	<div id="jumper">Content</div>
</div>

<div id="box2"></div>
```

```js
let jumper = document.getElementById("jumper");
let box1   = document.getElementById("box1");
let box2   = document.getElementById("box2");

wd_html_jump(jumper, [box1, box2]); //Element jumped from box 1 to box 2.
wd_html_jump(jumper, [box1, box2]); //Element jumped again to box 1.
```

### wd_html_load

```js
wd_html_load(elem, text, overlap)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||
|text||No||
|overlap||No||



### wd_html_nav

Defines display and inhibition of elements.

```js
wd_html_nav(elem, action)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem|HTML|No|HTML element to be applied to the action.|
|action|String|No|Action to be applied.|

Types of actions:

|Value|Description|
|:---:|:----------|
|show|Displays the element, if nothing else is preventing you from seeing it.|
|hide|Hides the element if nothing else is preventing this effect.|
|toggle|Toggles element display between `show` and `hide`.|
|next|Displays, within the child elements, the neighboring element next to the one being displayed and hides the others.|
|prev|Displays, within the child elements, the neighboring element before the one being displayed and hides the others.|

Display and inhibition takes place from the `js-wd-no-display` class attribute.




### wd_html_page

```js
wd_html_page(elem, page, size)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||
|page||No||
|size||No||



### wd_html_repeat

```js
wd_html_repeat(elem, json)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||
|json||No||



### wd_html_set

```js
wd_html_set(elem, attr, val)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||
|attr||No||
|val||No||



### wd_html_sort

```js
wd_html_sort(elem, order, col)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||
|order||No||
|col||No||



### wd_html_style

```js
wd_html_style(elem, styles)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||
|styles||No||



### wd_html_style_get

```js
wd_html_style_get(elem, css)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||
|css||No||



### wd_html_table_array

```js
wd_html_table_array(elem)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||



### wd_html_tag

```js
wd_html_tag(elem)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||



### wd_html_translate

```js
wd_html_translate(elem, json)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem||No||
|json||No||


### wd_html_vform

```js
wd_html_vform(list)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|list||No||



### wd_integer

```js
wd_integer(n, abs)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|n||No||
|abs||No||



### wd_is_leap

```js
wd_is_leap(y)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|y||No||



### wd_json

```js
wd_json(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input||No||



### wd_lang

```js
wd_lang(elem)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem|HTML|Yes|Reference HTML element to fetch the defined language (`lang` attribute).|

### wd_mask

```js
wd_mask(input, check, callback)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input||No||
|check||No||
|callback||No||



### wd_matrix_cell

```js
wd_matrix_cell(matrix, cell)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|matrix||No||
|cell||No||



### wd_matrix_data

```js
wd_matrix_data(matrix, x, y)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|matrix||No||
|x||No||
|y||No||



### wd_matrix_object

```js
wd_matrix_object(array)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|array||No||



### wd_mdc

```js
wd_mdc(a, b)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|a||No||
|b||No||



### wd_multiple_masks

```js
wd_multiple_masks(input, check, callback)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input||No||
|check||No||
|callback||No||



### wd_notify

```js
wd_notify(title, msg)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|title||No||
|msg||No||



### wd_no_spaces

```js
wd_no_spaces(txt, char)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|txt||No||
|char||No||



### wd_number_time

```js
wd_number_time(n)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|n||No||



### wd_num_fixed

```js
wd_num_fixed(n, ldec, lint)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|n||No||
|ldec||No||
|lint||No||



### wd_num_frac

```js
wd_num_frac(n)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|n||No||



### wd_num_local

```js
wd_num_local(n, currency)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|n||No||
|currency||No||



### wd_num_pow10

```js
wd_num_pow10(n, width)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|n||No||
|width||No||



### wd_num_round

```js
wd_num_round(n, width)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|n||No||
|width||No||



### wd_num_str

```js
wd_num_str(n, ratio)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|n||No||
|ratio||No||



### wd_num_type

```js
wd_num_type(n)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|n||No||



### wd_primes

```js
wd_primes(limit, decimal)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|limit||No||
|decimal||No||



### wd_read

```js
wd_read(elem, call, mode)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem|HTML|No|HTML element for file selection (_input:file_).|
|call|Function|No|Function to be called after loading the information.|
|mode|String|Yes|Type of information to be captured.|

It reads the files informed in the form field and, **after loading**, calls the specified function that will receive data from **each file individually**.

The _mode_ argument accepts the following options:

|Option|Description|
|:----:|:----------|
|text|Returns data from the file according to the [readAsText](https://developer.mozilla.org/en-US/docs/Web/API/FileReader/readAsText) method.|
|url|Returns data from the file according to the [readAsDataURL](https://developer.mozilla.org/en-US/docs/Web/API/FileReader/readAsDataURL) method.|
|binary|Returns data from the file according to the [readAsBinaryString](https://developer.mozilla.org/en-US/docs/Web/API/FileReader/readAsBinaryString) method.|
|buffer|Returns data from the file according to the [readAsArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/API/FileReader/readAsArrayBuffer) method.|

If the _mode_ argument is not given, the way to capture the information will be decided by the MIME type assigned to the file:

|MIME Type|Mode|
|:-------:|:--:|
|text|text|
|audio|url|
|image|url|
|video|url|
|Others|binary|

The function will receive an object containing the following information about the file:

|Key|Description|
|:-:|:--:|
|elem|HTML form element where the file was informed.|
|item|File index within the file list ([FileList](https://developer.mozilla.org/en-US/docs/Web/API/FileList)).|
|length|Total selected files ([FileList](https://developer.mozilla.org/en-US/docs/Web/API/FileList)).|
|name|File name ([File](https://developer.mozilla.org/en-US/docs/Web/API/File)).|
|size|File size ([File](https://developer.mozilla.org/en-US/docs/Web/API/File)).|
|type|MIME Type value of the file ([File](https://developer.mozilla.org/en-US/docs/Web/API/File)).|
|lastModified|Modified date ([File](https://developer.mozilla.org/en-US/docs/Web/API/File)).|
|data|Captured file information.|


### wd_replace_all

```js
wd_replace_all(input, search, change)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input||No||
|search||No||
|change||No||



### wd_request

```js
wd_request(action, pack, callback, method, async)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|action||No||
|pack||No||
|callback||No||
|method||No||
|async||No||



### wd_set_date

```js
wd_set_date(date, d, m, y)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|date||No||
|d||No||
|m||No||
|y||No||


### wd_str_date

```js
wd_str_date(val)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|val||No||


### wd_str_now

```js
wd_str_now()
```

### wd_str_number

```js
wd_str_number(val)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|val||No||



### wd_str_time

```js
wd_str_time(val)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|val||No||



### wd_svg_create

```js
wd_svg_create(type, attr)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|type||No||
|attr||No||



### wd_svg_dots

```js
wd_svg_dots(cx, cy, r, title, color)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|cx||No||
|cy||No||
|r||No||
|title||No||
|color||No||



### wd_svg_label

```js
wd_svg_label(x, y, text, point, vertical, color, bold)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x||No||
|y||No||
|text||No||
|point||No||
|vertical||No||
|color||No||
|bold||No||



### wd_svg_line

```js
wd_svg_line(x1, y1, x2, y2, width, title, color)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x1||No||
|y1||No||
|x2||No||
|y2||No||
|width||No||
|title||No||
|color||No||



### wd_svg_rect

```js
wd_svg_rect(x1, y1, x2, y2, title, color)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|x1||No||
|y1||No||
|x2||No||
|y2||No||
|title||No||
|color||No||



### wd_test

```js
wd_test(input, list)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input||No||
|list||No||



### wd_text_camel

```js
wd_text_camel(value)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|value||No||



### wd_text_caps

```js
wd_text_caps(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input||No||



### wd_text_clear

```js
wd_text_clear(value)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|value||No||



### wd_text_dash

```js
wd_text_dash(value)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|value||No||



### wd_text_toggle

```js
wd_text_toggle(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input||No||



### wd_time_ampm

```js
wd_time_ampm(h, m)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|h||No||
|m||No||



### wd_time_format

```js
wd_time_format(obj, char)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|obj||No||
|char||No||



### wd_time_iso

```js
wd_time_iso(number)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|number||No||



### wd_time_number

```js
wd_time_number(h, m, s)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|h||No||
|m||No||
|s||No||



### wd_url

```js
wd_url(name)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|name||No||



### wd_vtype

```js
wd_vtype(val)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|val||No||





<!----------------------------------------------------------------------------->

## Objects

### WD

```js
WD(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input|Any|No|Any valid value.|

It is, in fact, a function that returns the object appropriate to the type of information passed to the function.

This is the same function that the user accesses, but is for internal library use.

### WDarray

```js
WDarray(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input|Object|No|See [wd_vtype](#wd_vtype) and [WD](#wd) functions and the [WDmain](#wdmain) obejct.|

Object for array manipulation.

Inherits features from [WDmain](#wdmain).

### WDboolean

```js
WDboolean(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input|Object|No|See [wd_vtype](#wd_vtype) and [WD](#wd) functions and the [WDmain](#wdmain) obejct.|

Object for handling booleans.

Inherits resources from [WDmain](#wdmain).

### WDchart

```js
WDchart(box, title)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|box||No||
|title||No||

<!-- FIXME -->

### WDdate

```js
WDdate(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input|Object|No|See [wd_vtype](#wd_vtype) and [WD](#wd) functions and the [WDmain](#wdmain) obejct.|

Object for manipulating dates.

Inherits resources from [WDmain](#wdmain).

### WDdom

```js
WDdom(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input|Object|No|See [wd_vtype](#wd_vtype) and [WD](#wd) functions and the [WDmain](#wdmain) obejct.|

Object for manipulating HTML elements.

Inherits resources from [WDmain](#wdmain).

### WDform

```js
WDform(elem)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|elem|HTML|No|Element to be checked.|

<!-- FIXME -->



### WDfunction

```js
WDfunction(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input|Object|No|See [wd_vtype](#wd_vtype) and [WD](#wd) functions and the [WDmain](#wdmain) obejct.|

Object for manipulating functions.

Inherits resources from [WDmain](#wdmain).

### WDmain

```js
WDmain(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input|Object|No|An object containing the _value_ keys, which contain the value worked by the tool; _type_, which informs the type of information; and _input_, which holds the original value.|
|

Object for handling generic values.


### WDnull

```js
WDnull(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input|Object|No|See [wd_vtype](#wd_vtype) and [WD](#wd) functions and the [WDmain](#wdmain) obejct.|

Object for handling null values.

Inherits resources from [WDmain](#wdmain).

### WDnumber

```js
WDnumber(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input|Object|No|See [wd_vtype](#wd_vtype) and [WD](#wd) functions and the [WDmain](#wdmain) obejct.|

Object for manipulating numbers.

Inherits resources from [WDmain](#wdmain).

### WDobject

```js
WDobject(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input|Object|No|See [wd_vtype](#wd_vtype) and [WD](#wd) functions and the [WDmain](#wdmain) obejct.|

Object for manipulating objects.

Inherits resources from [WDmain](#wdmain).

### WDregexp

```js
WDregexp(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input|Object|No|See [wd_vtype](#wd_vtype) and [WD](#wd) functions and the [WDmain](#wdmain) obejct.|

Object for handling regular expressions.

Inherits resources from [WDmain](#wdmain).

### WDtext

```js
WDtext(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input|Object|No|See [wd_vtype](#wd_vtype) and [WD](#wd) functions and the [WDmain](#wdmain) obejct.|

Object for text manipulation.

Inherits resources from [WDmain](#wdmain).

### WDtime

```js
WDtime(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input|Object|No|See [wd_vtype](#wd_vtype) and [WD](#wd) functions and the [WDmain](#wdmain) obejct.|

Object for time manipulation.

Inherits resources from [WDmain](#wdmain).

### WDundefined

```js
WDundefined(input)
```

|Name|Type|Optional|Description|
|:--:|:--:|:-------|:----------|
|input|Object|No|See [wd_vtype](#wd_vtype) and [WD](#wd) functions and the [WDmain](#wdmain) obejct.|

Object for handling undefined values.

Inherits resources from [WDmain](#wdmain).
