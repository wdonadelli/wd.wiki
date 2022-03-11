# WD JS DOM Tools

This object promotes interaction with the "Document Object Model" (DOM) in order to save or dispense with the construction of small scripts.

The initial value cannot be modified by methods or attributes.

### self-return

Some methods of this object return to themselves (**AUTO**) allowing the application of several tools in sequence/cascade, as per the generic example below:

```js
let a = wd(html);
a.method1().method1().method2();
```

### Definitions

|Value|Description|
|:---:|:----------|
|Array|Simple list.|
|Matrix|List of lists (multidimensional array).|
|Number|Any numeric value.|
|Number¹|Integer.|
|AUTO|The object itself.|

## Attributes

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|`info`|Object|Getter|Returns information about the first, if more than one, HTML element.|
|`vform`|Boolean|Getter|Checks the validity of form data.|

The following attributes are returned by the `info` attribute:

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|`className`|String|Getter|Returns the value of the `class` attribute.|
|`index`|Number¹|Getter|Element position relative to its siblings (from zero).|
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
|[item](#item)||Function||
|[load](#load)|AUTO|Function||
|[nav](#nav)|AUTO|Function||
|[page](#page)|AUTO|Function||
|[repeat](#repeat)|AUTO|Function||
|[run](#run)|AUTO|Function||
|[set](#set)|AUTO|Function||
|[sort](#sort)|AUTO|Function||
|[style](#style)|AUTO|Function||
|[vstyle](#vstyle)||Function||


item: { /* retorna o item ou quantidade */
	value: function(i) return wd_array_item(this.valueOf(), i);
load: { /* carrega elementos HTML em forma de texto */
	value: function(text) return this.run(wd_html_load, text);
nav: {  /* define exibições e inibições de elementos */
	value: function(action) return this.run(wd_html_nav, action);
page: {  /* exibe determinados grupos de elementos filhos */
	value: function(page, size) return this.run(wd_html_page, page, size);
repeat: {  /* clona elementos por array repetindo-os */
	value: function(json) return this.run(wd_html_repeat, json);
run: { /* executa um job nos elementos */
	value: function(method) wd_dom_run.apply(this, arguments); return this;
set: {  /* define atributos/funcões no elemento */
	value: function(attr, val) return this.run(wd_html_set, attr, val);
sort: { /* ordena elementos filho pelo conteúdo */
	value: function(order, col) return this.run(wd_html_sort, order, col);
style: { /* remove disparadores */
	value: function(styles) return this.run(wd_html_style, styles);
vstyle: { /* devolve o valor do estilo especificado (só primeiro elemento) */
	value: function(css) return wd_html_style_get(this._value[0], css);




### data

```js
wd(html).data(obj)
```
|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`obj`|Object|Yes|Defines attribute names and their contents.|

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
|`chars`|Number¹|No|Search when a minimum number of characters is entered in `search` (Default `1`).|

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






<!--==========================================================================================================-->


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
|`obj`|Object|Yes|Attribute manipulation instructions.|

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







































### action

It is a method that defines actions for the element. **[Returns the object itself](#self-return)**.

```js
action(act)
```

**Note**: To increase compatibility, it is suggested that the name of the HTML element attributes be written in lower case.

`act`: It is a string that represents the behavior to be applied to the element, as shown below:

- _open_: If the element contains the open attribute, it will be set to true. Otherwise, the wd-open class will be added to the element becoming dependent on the style sheet.
- _close_: If the element contains the open attribute, it will be set to false. Otherwise, the wd-open class, if any, will be removed from the element.
- _toggle-open_: Toggles between "open" and "close".
- _tab_: Displays only the element informed, your brothers will be hidden.
- _next_: Similar to the "tab" action, but displays the next sibling element. The input element must be the parent element of the sibling elements.
- _prev_: Like the "next" action, but displays the previous sibling element.
- _show_: Shows the element.
- _hide_: Hides the element.
- _toggle-show_: Toggles between "show" and "hide".
- _check_: Check input elements of type radio or checkbox.
- _uncheck_: Uncheck input elements of type radio or checkbox.
- _toggle-check_: Toggles the check of the input elements of the type radio or checkbox.
- _enable_: Enables the form element.
- _disable_: Disables the form element.
- _toggle-enable_: Change the enabling of form elements.
- _clean_: Clears the content of the element. 
- _del_: Removes the element from DOM.

### class

It is a method that manipulates the `class` attribute. **[Returns the object itself](#self-return)**.

```js
class(list)
```

`list`: It is an object that accepts three keys: "add", "del" and "toggle", executed in this order. The key values ​​are strings that represent the value to be added, removed, or toggled, respectively. If there are more than one attribute to set, the values ​​must be separated by white space. If the value is null the value of the class attribute will be empty.

```js
wd(document.body).class({
	add: "css1 css2",
	del: "css3"
});

wd$("div").class(null);
```


### getStyle

It is a method that returns an array with the style of the component elements of the object. To know the requested style of a certain element, it is necessary to reference it by the array index.

```js
getStyle(css)
```

`css`: It is the name of the style attribute to search. The function return is an array whose items correspond to the values ​​of the attribute indicated in the argument for each element. It does not have self-return behavior.


### item

It is a method that returns the element contained in the element set from its numeric reference information.

```js
item(index)
```

`index`: (optional) It is a argument that indicates the element to return. The elements are organized as a list, each index in the list has a respective element. The operation of the method is similar to the method of the same name as the [WD JS Array Tools](wd-js-array-tools#item). The default value is zero.

### load

It is a method that loads HTML text content into the element similar to the innerHTML attribute. **[Returns the object itself](#self-return)**.

```js
load(html)
```

`html`: (optional) It's HTML content.

### matrix

It is a method that obtains the data from tables (tag table) and converts them to the format of numbers or text, as the case may be.

```js
matrix()
```

The method returns a list of objects, the size of which depends on the number of tables entered in the input field, containing the following attributes:

- `title`: Records the name of the table.
- `header`: List containing the column names of the table.
- `matrix`: Two-dimensional list whose primary index identifies the rows and the secondary index identifies the columns (`[rows, columns]`).

### page

It is a method that divides the child elements into defined quantity groups and display a given group, leaving the others inhibited.  **[Returns the object itself](#self-return)**.

```js
page(page, size)
```

`page`: It is a integer that indicates the group to be displayed. Zero indicates the first group, 1 the second group, -1 the last group, -2 the penultimate group, and so on. If the reported value exceeds the number of groups, the threshold group is displayed, that is, the first or last group, as the case may be.

`size`: It is Integer that indicates the size of each group. If the number is greater than zero and less than or equal to one, the size of the group will be defined by percentage.

### repeat

It is a method that clones the children of an HTML element from an **array of objects** whose keys indicate the reference and the respective value, the information to be replaced. Cloning will be performed if "model child elements" are defined. The number of clones will be equal to the number of items in the matrix and the reference in the child elements must be enclosed in double keys as follows: `{{key}}`. **[Returns the object itself](#self-return)**.

```js
repeat(array)
```

`array`: (optional) It is the array of objects.

### run

It is a method that runs through all the elements of the object and executes a specified script. **[Returns the object itself](#self-return)**.

```js
run(method)
```

`method`: The argument is the function to be performed for each element of the object. The function accepts an argument that will reference the elements individually.

```js
wd$("div").run(function(x) {
	x.style.color = "#000000"
});
```

### sort

It is a method that sorts the child elements in ascending or descending order. **[Returns the object itself](#self-return)**.

```js
sort(order, col)
```

`order`: (optional) It is the number that indicates the order. If less than zero, decreasing, otherwise increasing. The default value is 1.

`col`: (optional) It is a positive integer indicating the column to use as a reference to define the sort order. If the child elements to be sorted also have children (columns), you can use these elements as a parameter for sorting (for example, td elements, children of tr, from a table). The value starts at zero (first child) and cannot be greater than the number of children of the element to be sorted.

### style

It is a method that manipulates the style attribute. **[Returns the object itself](#self-return)**.

```js
style(list)
```

`list`: It is an object whose keys and values ​​represent, respectively, CSS attributes and values. Keys can be in CSS or camelCase style. If the value is null the value of the style attribute will be empty. If the attribute does not exist, it can be ignored.

```js
wd$("div").style({
	backgroundColor: "#000000",
	color: "#FFFFFF"
});
```

### toString

It is a method that returns the browser default value.

```js
toString()
```

### valueOf

It is a method that returns an array of the reported elements.

```js
valueOf()
```
