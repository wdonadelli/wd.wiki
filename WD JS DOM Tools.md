# WD JS DOM Tools

This object promotes interaction with the "Document Object Model" (DOM) in order to save or dispense with the construction of small scripts.

The initial value cannot be modified by methods or attributes.

### self-return

Some methods of this object return to themselves (**AUTO**) allowing the application of several tools in sequence/cascade, as per the generic example below:

```js
let a = wd(html);
a.method1().method1().method2();
```

## Attributes

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|`info`|Object|Getter|Returns information about the first, if more than one, HTML element.|
|`vform`|Boolean|Getter|Checks the validity of form data.|

The following attributes are returned by the `info` attribute:

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|`className`|String|Getter|Returns the value of the `class` attribute.|
|`index`|Integer|Getter|Element position relative to its siblings (from zero).|
|`table`|Array|Getter|In case of a table, returns its data matrix (default value `null`).|
|`tag`|String|Getter|Tag name.|
|`text`|String|Getter|Textual content of the element.|
|`type`|String|Getter|In case of form element, returns its type (default value `null`).|
|`value`|See [type](WD-JavaScript-Tools#type)|Getter|Returns the content of the "value" attribute, for form only (default value `null`)|

The `vform` attribute will return false if there is, within the element set, any form element properly implemented but with an invalid value, otherwise it will return true. See the [Data Package](WD-JavaScript-Tools#data-package) section.

```html
<form>
	<label>Label</label>
	<input type="search" class="my-class" value="My Value" name="search" />
	<input type="number" min="0" max="10" value="100" name="number" />
</form>
```

```js
let e1 = wd.$("label");
e1.info;
/* returns {
	tag: "label", value: null, type: null, text: "Label", className: "", index: 0, table: null
} */

let e2 = wd.$("input[type=search]");
e2.info;
/* returns {
	tag: "input", value: "My Value", type: "search", text: "", className: "my-class", index: 1, table: null
} */

let e3 = wd.$("input[type=number]");
e3.info;
/* returns {
	tag: "input", value: 100, type: "number", text: "", className: "", index: , table: null
} */

let f = wd.$$("form > *");
f.vform; /* returns false (number type: 100 > 10) */
document.querySelector("input[type=number]").value = 5;
f.vform; /* returns true (number type: 0 <= 5 <= 10) */
```

## Methods

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|[addHandler](#addHandler)|AUTO|Function|Adds triggers to the element set.|
|[chart](#chart)|Boolean|Function|Create 2D line and column charts.|
|[css](#css)|AUTO|Function|Handles the `class` HTML attribute.|
|[data](#data)|AUTO|Function|Handles the `dataset` attribute (`data-`).|
|[delHandler](#delHandler)|AUTO|Function|Removes triggers from the element set.|
|[filter](#filter)|AUTO|Function|Filters the child elements and display only those whose textual content matches the specified value.|
|[form](#form)|String/Object|Function|Gets data from HTML forms.|
|[full](#full)|AUTO|Function|Makes the first element of the set fullscreen.|
|[item](#item)|Integer|Function|Returns the specified element or the length of the element list.|
|[load](#load)|AUTO|Function|Transforms textual HTML content into an HTML object and adds it to the specified element (similar to `innerHTML`).|
|[nav](#nav)|AUTO|Function|Defines display, hide, and navigation actions for elements.|
|[page](#page)|AUTO|Function|Defines a sequential range of child elements to display.|
|[repeat](#repeat)|AUTO|Function|Clones child elements from a reference list.|
|[run](#run)|AUTO|Function|It loops through all specified elements and runs a defined script.
|[set](#set)|AUTO|Function|Sets attributes or performs methods to group elements.|
|[sort](#sort)|AUTO|Function|Orders the child elements according to their textual content.|
|[style](#style)|AUTO|Function|Sets styles to the specified elements (HTML style attribute).|
|[vstyle](#vstyle)||Function||







### addHandler

```js
wd(html).addHandler(events);
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`events`|Object|Yes|Definition of events and triggers.|

The `events` object has as an attribute the name of the event to be observed and as a value the function to be triggered when the event occurs. Event names are not case sensitive and may or may not be prefixed with "on".

```js
function alert1() {
	alert("A click was performed.");
}

function alert2() {
	alert("A double click was performed.");
}

let h = wd.$$("button");
h.addHandler({
	click: alert1,
	dblclick: alert2
});
```

### chart

```js
wd(html).chart(data, title, xlabel, ylabel)
```
|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`data`|Array|Yes|Datasets to be plotted.|
|`title`|String|No|Chart title.|
|`xlabel`|String|No|X axis name.|
|`ylabel`|String|No|Y-axis name.|

The graphic will **only** be built on the first element of the set of HTML elements which, preferably, should be a generic container (`section`, `div`, `article`...).

The `data` argument will consist of objects with the following attributes:

|Name|Type|Mandatory|Description|
|:--:|:--:|:-------:|:----------|
|`x`|Array|Yes|x-axis values.|
|`y`|Array/Function|Yes|Y-axis values or a function to be plotted.|
|`label`|String|No|Name of set x-y.|
|`type`|String|No|Specifies the type of data to be plotted.|

The possible values of the `type` attribute are:

|Type|Description|Reference|
|:--:|:----------|:-------:|
|`compare`|Column-shaped comparative chart.|[cmp](WD-JS-Array-Tools#complex-statistical-data-x-and-y)|
|`avg`|Average value of a dataset (points connected by straight lines).|[ravg](WD-JS-Array-Tools#complex-statistical-data-x-and-y)|
|`sum`|Approximate sum of curve height (points connected by straight lines).|[rsum](WD-JS-Array-Tools#complex-statistical-data-x-and-y)|
|`lin`|Linear regression.|[rlin](WD-JS-Array-Tools#complex-statistical-data-x-and-y)|
|`exp`|Exponential regression.|[rexp](WD-JS-Array-Tools#complex-statistical-data-x-and-y)|
|`geo`|Geometric regression.|[rgeo](WD-JS-Array-Tools#complex-statistical-data-x-and-y)|

If the `type` attribute is not included or is not informed, no analysis will be performed, only linear plotting.

Except for the `compare` type, which accepts strings as values for the x-axis, both the x-axis and the y-axis will only accept finite values.

To plot `compare` type chart, all datasets must be of this type (`data`argument).

If the analyzes result in non-finite values with insufficient amount of data, it will return false.


```html
<div id="chart"></div>
```

```js
let h = wd.$("#chart");
let data = [
	{x: [0, 1, 2, 3], y: [0.1, 2.2, 3.9, 6], label: "Example 1", type: null}
];
h.chart(data, "TITLE", "XXXX", "YYYY");
```

![Example 1 (plotting on the x-y plane): simple](images/chart1.png)

```js
data = [
	{x: [0, 1, 2, 3], y: [0.1, 2.2, 3.9, 6], label: "Linear Regression", type: "lin"}
];
h.chart(data, "TITLE", "XXXX", "YYYY");
```

![Example 1 (plotting on the x-y plane): linear regression](images/chart2.png)

```js
data = [
	{x: [0, 1, 2, 3], y: [0.1, 2.2, 3.9, 6], label: "Linear Regression", type: "lin"},
	{x: [0, 1, 2, 3], y: [0.2, 2.9, 11.9, 27.3], label: "Geometric Regression", type: "geo"}
];
h.chart(data, "TITLE", "XXXX", "YYYY");
```

![Example 1 (plotting on the x-y plane): linear and geometric regression](images/chart3.png)

```js
data = [
	{x: [0, 2*Math.PI], y: Math.sin, label: "Function", type: null}
];
h.chart(data, "TITLE", "XXXX", "YYYY");
```

![Example 1 (plotting on the x-y plane): sine function](images/chart4.png)


```js
data = [
	{x: [0, 1, 2, 3], y: [4, 5, 3, 6], label: "Sum", type: "sum"}
];
h.chart(data, "TITLE", "XXXX", "YYYY");
```

![Example 1 (plotting on the x-y plane): summation](images/chart5.png)

```js
data = [
	{x: [0, 1, 2, 3], y: [4, 5, 3, 6], label: "Average", type: "avg"}
];
h.chart(data, "TITLE", "XXXX", "YYYY");
```

![Example 1 (plotting on the x-y plane): average](images/chart6.png)


```js
data = [
	{x: ["A", "B", "B", "C"], y: [40, 100, 15, 75], label: "Sum", type: "compare"}
];
h.chart(data, "TITLE", "XXXX", "YYYY");
```

![Example 1 (plotting on the x-y plane): comparative](images/chart7.png)

### css

```js
wd(html).css(obj)
```
|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`obj`|Object/Null|Yes|Attribute manipulation instructions.|

If the argument is `null`, the attribute content will be cleared.

The argument object accepts the following attributes:

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|`add`|String|Function|CSS identifier to be inserted.|
|`del`|String|Function|CSS identifier to be removed.|
|`tgl`|String|Function|CSS identifier to be toggled.|
|`rpl`|String|Function|CSS identifier to be replaced.|

Each CSS identifier, if more than one, must be separated by a white space.

In the case of the `rpl` attribute, only two values must be informed, the one to be located and its substitute.

```js
let a = wd.$$("div");
a.css({
	add: "css1 css2",
	del: "css3",
	tgl: "css4 css5",
	rpl: "css6 css7"
});
```

In the example above, all `div` elements will have the identifiers `css1` and `css2` added, the identifier `css3` removed, the identifiers `css4` and `css5` added, if they do not exist, otherwise they will be removed, and replaced the identifier `css6` by `css7` in the HTML attribute `class`.


### data

```js
wd(html).data(obj)
```
|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`obj`|Object/Null|Yes|Defines attribute names and their contents.|

- If the value of the argument is `null`, all `dataset` (`data-`) attributes will be deleted from the element set.
- If the attribute value is null, the respective `dataset` attribute will be deleted from the elements set.
- Composite attributes can be represented by dashes or camelCase.
- This method is the **standard way** to define `dataset` in the library.


```js
let h = wd(document.body)
h.data({
	attr: "attr1",      /* defines data-attr="attr1" */
	attr-base: "attr2", /* defines data-attr-base="attr2" */
	attrTest: "attr3",  /* defines data-attr-test="attr3" */
	attrNone: null      /* removes data-attr-none */
});
h.data(null); /* removes all "data-" attributes */
```

### delHandler

```js
wd(html).delHandler(events)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`events`|Object|Yes|Definition of events and triggers.|

It works like the (#addHandler)[addHandler] method, but in the sense of removing triggers.

```js
let h = wd.$$("button");
h.delHandler({
	click: alert1,
	dblclick: alert2
});
```
### filter

```js
wd(html).filter(search, chars)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`search`|RegExp/String|Yes|Fragment to be located.|
|`chars`|Integer|No|Search when a minimum number of characters is entered in `search` (Default `1`).|

If `search` is a String, the search will be of type _ignore case_, if it is a regular expression, it will obey the expression.

If `chars` is greater than zero, and the number of characters in `search` is less than that specified in `chars`, the search will return all elements. If `chars` is less than zero, in the same situation, considering the absolute value, no element will be displayed. The number of characters does not apply to the regular expression.

```html
<ul>
	<li>0 Mario</li>
	<li>1 Mary</li>
	<li>2 Paul</li>
	<li>3 Lucas</li>
	<li>4 Maria</li>
	<li>5 Alfred</li>
	<li>6 Lisa</li>
</ul>
```

```js
let h = wd.$("ul");
h.filter("MAR");     /* displays children 0, 1 and 4. */
h.filter(/MAR/);     /* no child elements are displayed. */
h.filter(/MAR/i);    /* displays children 0, 1 and 4. */
h.filter("MAR", 4);  /* all child elements are displayed. */
h.filter("MAR", -4); /* no child elements are displayed. */
```

### form

```js
wd(html).form(get)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`get`|Boolean|No|Indicates whether the method of getting data is of type `GET` (default value is false).|

See the [Data Package](WD-JavaScript-Tools#data-package) section.

The method does not check the validity of the form data. For that see the [vform](#vform) attribute.

```html
<form>
	<label>Label</label>
	<input type="search" class="my-class" value="My Value" name="search" />
	<input type="number" min="0" max="10" value="100" name="number" />
</form>
```

```js
let f  = wd.$$("form > input");
f.form(true); /* returns "search=My%20Value&number=100" */
f.form();     /* returns a FormData object */
```

### full

```js
wd(html).full(exit)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`exit`|Boolean|No|Sets the output of full screen mode. (default value is false).|

Depending on where the method is called, the browser may reject execution.

```js
let f  = wd.$$("*");
f.full();     /* Makes the first element full screen. */
f.full(true); /* Takes the first element out of fullscreen mode. */
```

### item

```js
wd(html).item(index)
```

It works similarly to the method of the same name for objects of type array (see [item](WD-JS-Array-Tools#item)).

### load

```js
wd(html).load(text)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`text`|String|No|It's HTML content.|

If the argument is not informed, the internal content of the element will be cleared.


```html
<article id="parent"></article>
```

```js
let h = wd.$("#parent");
h.load("<section>My Section!</section>");
```

```html
<!-- defines -->
<article id="parent"><section>My Section!</section></article>
```

### nav

```js
wd(html).nav(action)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`action`|String|No|Action to be performed.|

The following actions are defined:

|Value|Description|
|:---:|:----------|
|`show`|Displays the element if it was hidden by the same method.|
|`hide`|Hide the element.|
|`toggle`|Toggles the display between `show` and `hide`.|
|`next`|Displays **only** the first element or the next non-hidden element, depending on whether there are hidden elements.|
|`prev`|Displays **only** the last element or the previous unhidden element, depending on whether there are hidden elements.|
|`x:y`|Shows (`x > y`) or hides (`x < y`) a range of elements (`n` and `m` are positive integers).|
|default|If the argument is not given, it will hide sibling elements and display only the defined element.|

Actions `prev`, `next`, and `x:y` apply to **child** elements, the others to the element itself.


```html
<ul id="list">
	<li id="item0">Item 0</li>
	<li id="item1">Item 1</li>
	<li id="item2">Item 2</li>
	<li id="item3">Item 3</li>
	<li id="item4">Item 4</li>
</ul>
```

```js
let list = wd.$("#list");
list.nav("hide");     /* Hide the list. */
list.nav("show");     /* Display the list. */
list.nav("toggle");   /* Hide the list. */
list.nav("toggle");   /* Display the list. */
list.nav("next");     /* Displays only item 0. */
list.nav("next");     /* Displays only item 1. */
list.nav("next");     /* Displays only item 2. */
list.nav("prev");     /* Displays only item 1. */
list.nav("prev");     /* Displays only item 0. */
list.nav("prev");     /* Displays only item 4. */
list.nav("1:3");      /* Display only items 1 to 3. */
list.nav("3:1");      /* Hide only items 1 to 3. */
wd.$("#item2").nav(); /* Displays only item 2. */
```

### page

```js
wd(html).page(page, size)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`page`|Integer/String|Yes|Defines the range to be displayed.|
|`size`|Integer|Yes|Sets the size of the range.|

- if `size` < `0`, get the whole sample;
- if `size` < `1`, get a fraction of the sample;
- if `size` >= `1`, get the sample.
- if `size` = `0`, it will be considered as 1 (minimum value);
- if `page` < `0`, display the last group (page);
- if `size` &times; `page` >= number of children, display last group;
- if `page`= `"+"`, display the next group; and
- if `page` = `"-"`, display the previous group.

```html
<ul id="list">
	<li>Item 0</li>
	<li>Item 1</li>
	<li>Item 2</li>
	<li>Item 3</li>
	<li>Item 4</li>
	<li>Item 5</li>
	<li>Item 6</li>
	<li>Item 7</li>
</ul>
```

```js
let list = wd.$("#list");
list.page(0, 4);   /* Displays items from 0 to 3 */
list.page(0, 3);   /* Displays items from 0 to 2 */
list.page(1, 3);   /* Displays items from 3 to 5 */
list.page("+", 3); /* Displays items from 6 to 7 (next) */
list.page("-", 3); /* Displays items from 3 to 5 (previus) */
list.page(-1, 3);  /* Displays items from 6 to 7 (last page) */
list.page(1, -1);  /* Displays items from 0 to 7 (all) */
list.page(1, 1/4); /* Displays items from 2 to 3 (size = 1/4*8 => 2) */
```

### repeat

```js
wd(html).repeat(json)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`json`|Array|Yes|List of objects whose attributes represent the referential and their values the content to be defined.|

Cloning will be performed from an initial template. The number of cloned children is equal to the number of items in the list. The reference in the child elements must be enclosed in double braces like this: `{{key}}`.

```html
<ul id="template">
	<li>{{key1}} - {{key2}}</li>
</ul>
```

```js
let obj = [
	{key1: "One",   key2: "I"},
	{key1: "Two",   key2: "II"},
	{key1: "Three", key2: "III"},
	{key1: "Four",  key2: "VI"},
	{key1: "Five",  key2: "V"}
];

let list = wd.$("#template");
list.repeat(obj);
```

```html
<ul id="template">
	<li>One - I</li>
	<li>Two - II</li>
	<li>Three - III</li>
	<li>Four - IV</li>
	<li>Five - V</li>
</ul>
```

### run

```js
wd(html).run(method)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`method`|Function|Yes|Function to apply to each element of the specified group.|

Each element of the group will be assigned as an argument of the function.


```js
function red(x) {
	x.style.color = "#FF0000";
	x.style.backgroundColor = "#FFFFFF";
}

let h = wd.$$("div");
h.run(red); /* all div elements will have red color and white background */
```

### set

```js
wd(html).set(attr, val)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`attr`|String|Yes|Name of the attribute or method linked to the element.|
|`val`|Any|No|Value to assign to the attribute or to be passed to the method.|

- It is not possible to pass more than one argument when `attr` is a method identifier.
- If the `val` argument is a question mark (`"?"`), the key matches an attribute, and the attribute's value is boolean, the value will toggle between `true` and `false`.


```js
let h = wd.$$("input[type=checkbox]");
h.set("checked", true); /* All checkboxes will be checked. */
h.set("checked", "?");  /* All checked checkboxes will be unchecked with valid reciprocal. */
h.set("click");         /* Promotes a click() on elements. */
```

### sort

```js
wd(html).sort(order, col)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`order`|Finite|No|If negative, sort descending, otherwise ascending (default `1`).|
|`col`|+Integer|No|Indicates the column number (from zero) to use as a reference to define the sort order.|

For elements organized similarly to the HTML `table` element, where there is a parent container (**table**) with child elements (**rows**) containing other elements (**columns**), the `col` argument can be used to indicate the reference content to define the sorting the rows based on the defined column, which starts at zero and goes up to `n-1` columns.

The sorting rule is defined in the [sort](WD-JS-Array-Tools#attributes) attribute for elements of type `array`.

```html
<ul>
	<li>C</li>
	<li>B</li>
	<li>D</li>
	<li>A</li>
</ul>
```

```js
let h = wd.$("ul");
h.sort();   /* Sorting list in ascending order */
h.sort(-1); /* Sorting list in descending order */
```

```html
<table>
	<thead>
		<tr><th>Col 0</th><th>Col 1</th><th>Col 2</th></tr>
	</thead>
	<tbody>
		<tr><td>H</td><td>G</td><td>A</td></tr>
		<tr><td>S</td><td>C</td><td>L</td></tr>
		<tr><td>Y</td><td>J</td><td>R</td></tr>
		<tr><td>L</td><td>K</td><td>E</td></tr>
	</tbody>
</table>
```

```js
let h = wd.$("tbody");
h.sort(1, 1);  /* Sorting the table (tbody) in ascending order with reference to column 1. */
h.sort(-1, 0); /* Sorting the table (tbody) in descending order with reference to column 0. */
```

### style

```js
wd(html).style(styles);
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`styles`|Object/Null|Yes|Definition of events and triggers.|

If the argument is `null`, the attribute content will be cleared.

The argument has as key the name of the attribute to be defined and as value the value of the respective attribute.


```js
let stl = {
	"background-color": "#00FF00",
	"marginTop": "10px",
	"color": "#0000FF"
};

let h = wd.$$("div");
h.style(null); /* The style attribute of all div elements will have the clean attribute. */
h.style(stl)   /* All div elements will have the styles defined by the argument. */
```


<!----------------------------------------------------------------------------->
vstyle: { /* devolve o valor do estilo especificado (só primeiro elemento) */
	value: function(css) return wd_html_style_get(this._value[0], css);







### getStyle

It is a method that returns an array with the style of the component elements of the object. To know the requested style of a certain element, it is necessary to reference it by the array index.

```js
getStyle(css)
```

`css`: It is the name of the style attribute to search. The function return is an array whose items correspond to the values ​​of the attribute indicated in the argument for each element. It does not have self-return behavior.

