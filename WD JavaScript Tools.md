# WD JavaScript Tools

This library module consists of a set of JavaScript tools implemented through methods and attributes that, depending on the nature of the element, return a given object with specific attributes and methods.

The toolset is called by the `wd` function, a constant. This function takes an argument that will define the object to be returned and the respective binding tools. Its syntax is as follows:

```js
wd(value)
```

The value, depending on its nature, can be informed in the standard JavaScript format or in the form of a String with certain characteristics. Whitespace, in the case of Strings, at the beginning and at the end <u>will be ignored</u>.

### Sections

- [Static Attributes](#static-attributes)
- [Static Methods](#static-methods)
- [Inherited Attributes](#inherited-attributes)
- [Inherited Methods](#inherited-methods)
- [Specific Objects](#specific-objects)

### Definitions

|Value|Description|
|:---:|:----------|
|Any|Any value.|
|Array|Simple list.|
|Matrix|List of lists (multidimensional array).|
|Number|Any numeric value (Except `NaN`).|
|Integer|Integer.|
|+Integer|Positive integer.|
|-Integer|Negative integer.|
|Float|Floating number.|
|+Float|Positive floating number.|
|-Float|Negative floating number.|
|Finite|Finite number.|
|+Finite|Positive finite number.|
|-Finite|Negative finite number.|
|Object|Especially of type `{...}` or other non-delimited types constructed this way.|
|Null|Value of type `null`|
|AUTO|The object itself.|
|CSS|CSS Selector (String).|

## Static Attributes

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|`version`|String|Getter|Returns the library version identifier.|
|`lang`|String|Getter|Returns the language defined on the page or by the browser ([ISO 3166](https://www.iso.org/iso-3166-country-codes.html) [ISO 639](https://www.iso.org/iso-639-language-codes.html)).|
|`today`|Object|Getter|Returns an object of type [date](WD-JS-Date-Tools) whose value is the current date.|
|`now`|Object|Getter|Returns an object of type [time](WD-JS-Time-Tools) whose value is the current time.|

```js
wd.lang;  /* returns, for example, pt-BR, en-US... */

let current = new Date();

wd.today;
/* It is similar to */
wd(current);

wd.now;
/* It is similar to */
wd(current.toTimeString().split(" ")[0]));
/* only if the toTimeString method returns a String that starts with the format "HH:MM:SS " */
```

## Static Methods

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:----------|
|[$](#query-selector)|Object|Function|Returns an object of type [DOM](WD-JS-DOM-Tools) referencing an HTML element identified by a CSS selector.|
|[$$](#query-selector)|Object|Function|Returns an object of type [DOM](WD-JS-DOM-Tools) referencing a set of HTML elements identified by a CSS selector.|

### Query Selector

```js
wd.$(css, root)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`css`|CSS|Yes|CSS selector that identifies the HTML element.|
|`root`|DOM|No|Reference HTML element to search for child elements (default `document`).|

```js
wd.$$(css, root)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`css`|CSS|Yes|CSS selector that identifies a set of HTML elements.|
|`root`|DOM|No|Reference HTML element to search for child elements (default `document`).|

```js
wd.$("div");
/* It is similar to */
wd(document.querySelector("div"));

wd.$$("div");
/* It is similar to */
wd(document.querySelectorAll("div"));
```

## Shared Attributes

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:----------|
|`type`|String|Getter|Returns the nature of the value.|
|`finite`|Boolean|Getter|Returns `true` if the argument is a number other than infinity, otherwise `false`.|

Below is a table informing the existing types:

|Description|Type|Example|
|:----------|:--:|:-----:|
|JS null value|null||
|Empty string|null|`""`|
|String with blank characters|null|`"   "`|
|JS undefined value|undefined||
|JS boolean value|boolean||
|JS Boolean object|boolean||
|JS instance of HTMLElement object|dom||
|JS instance of SVGElement object|dom||
|JS instance of NodeList object|dom||
|JS instance of HTMLCollection object|dom||
|JS instance of HTMLAllCollection object|dom||
|JS instance of HTMLOptionsCollection object|dom||
|JS instance of HTMLFormControlsCollection object|dom||
|JS functions|function||
|JS Function object|function||
|JS RegExp object|regexp||
|JS Array object|array||
|JS Object object|object||
|JS Date object|date||
|String in date format: DD/MM/YYYY|date|`"15/04/2010"`|
|String in date format: MM.DD.YYYY|date|`"04.15.2010"`|
|String in date format: YYYY-MM-DD|date|`"2010-04-15"`|
|String in time format: H:MM AMPM|time|`"9:45pm"`, `"09:45 AM"`|
|String in time format: HH:MM:SS|time|`"9:45"`, `"09:45"`, `"24:45:00"`, `"00:45"`|
|JS number value, except NaN|number||
|JS Number object, except NaN;|number||
|String in number format, except NaN and Infinity|number|`"1"`, `"-3e10"`, `".45"`|
|String in factorial format|number|`"1!"`, `"3!"`|
|String in percentage format|number|`"-4.56%"`, `"3.4e-2%"`|
|JS string value that doesn't fit into other types.|text||
|JS String object that doesn't fit into other types.|text||
|Types not previously specified|unknown||

```js
let a = wd("15/04/2010");
a.type;   /* returns "date" */
a.finite; /* returns false */
let b = wd("9:45 am");
b.type;   /* returns "time" */
b.finite; /* returns false */
let c = wd(" 45% ");
c.type;   /* returns "number" */
a.finite; /* returns true */
```

## Shared Methods

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:----------|
|[notify](#notify)|null|Function|Issues a notification in the browser.|
|[send](#send)|Boolean|Function|Tool to execute web requests.|
|[signal](#signal)|null|Function|Emits a temporary message on the screen.|
|[toString](#tostring)|String|Function|Returns the textual representation of the element.|
|[valueOf](#valueof)|Number|Function|Returns the numeric representation of the element.|

### notify

```js
wd(value).notify(title)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`title`|String|No|Defines the notification title (default empty string).|

If the browser does not contemplate such a task, the [signal](#signal) method is called.

```js
let a = wd("Notification content.");
a.notify("Notification Title.");
```

### send

```js
wd(value).send(action, callback, method, async)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`action`|String|Yes|Defines the path/file for sending information.|
|`callback`|Function|No|Defines the function to be performed during the request (default: `null`).|
|`method`|String|No|Defines the type of request to be made (default: `"POST"`).|
|`async`|Boolean|No|Defines whether the request will be asynchronous (default: `true`).|

The `callback` function accepts an argument that will receive the status of the request, an object with the following characteristics:

|Name|Returns|Type|Description|
|:--:|:-----:|:--:|:----------|
|`closed`|Boolean|Attribute|Informs if the request has already been closed.|
|`status`|String|Attribute|Informs the status of the request.|
|`total`|Number|Attribute|Informs the total size (bytes) of the request, if available|
|`loaded`|Number|Attribute|Informs the partial size (bytes) of the request, if available.|
|`request`|Object|Attribute|Returns the request's constructor object (`XMLHttpRequest`).|
|`abort`|Void|Function|Stop the request.|
|`time`|Number|Getter|Returns the elapsed time of the request in milliseconds.|
|`progress`|Number|Getter|Informs, when convenient, the progress of the request (from `0` to `1`).|
|`text`|String|Getter|Returns the textual content of the request, if any, its default value being `null`.|
|`xml`|XML DOM|Getter|Returns the tree of the XML content of the request, if any, its default value being `null`.|
|`json`|JSON Object|Getter|Returns the JSON content of the request, if any, its default value being `null`.|
|`csv`|Array|Getter|Returns the contents of a CSV file in array form, if any, its default value being `null`.|

Possible values for the `status` attribute are:

|Value|Description|
|:---:|:----------|
|`"UNSENT"`|Requisition not started.|
|`"OPENED"`|Requisition initiated.|
|`"HEADERS"`|Header reading performed.|
|`"LOADING"`|Loading response.|
|`"UPLOADING"`|Updating information.|
|`"DONE"`|Successfully completed request.|
|`"NOTFOUND"`|Path/file not found.|
|`"ABORTED"`|Aborted request.|
|`"ERROR"`|An error occurred in the request.|
|`"TIMEOUT"`|Request waiting time ended.|

```js
function printf(x) {
	/* Print file contents */
	if (x.close && x.text !== null)
		console.log(x.text);
}

wd(value).send("MyFile.txt", printf, "GET");
```

If the form is not validated (See [vform](WD-JS-DOM-Tools#vform) attribute) or if a mistake is identified **prior** to sending the data, the method will return `false`, otherwise, `true`.

#### Data Package

The data packet to be sent in the request depends on the type of information registered.

The packet will be sent in the format `{value: data}`. The default behavior is to send the content returned by the [toString](#tostring) method.

If the send method is `POST`, the data will be stored in a `FormData` object. If the browser does not support the aforementioned object or the method is different, the information will be sent in the form of textual serialization. See the [form](WD-JS-DOM-Tools#form) method.

```js
let a = wd(data);

a.send("file", null, "POST");
/* The sending packet looks like */
let post = new FormData();
post.append("value", a.toString());

a.send("file", null, "GET");
/* The sending packet looks like */
a.send("file?value="+a.toString(), null, "GET");
```

If the data type is `number`, the [valueOf](#valueof) method will be used instead of [toString](#tostring).

If the data type is `dom`, the information sent will be that available in HTML form elements that that contain the `name` and `value` attributes defined. Form elements are considered to be those with the `textarea`, `select` and `input` tags, except for the button type.

```html
<form>
	<input type="text" name="input1" value="value1" />
	<input type="text" name="input2" value="value2" />
</form>
```

```js
let a = wd.$$("input");

a.send("file", null, "POST");
/* The sending packet looks like */
let post = new FormData();
post.append("input1", "value1");
post.append("input2", "value2");

a.send("file", null, "GET");
/* The sending packet looks like */
a.send("file?input1=value1&input2=value2", null, "GET");
```

The behavior of `select` and `file` (`input`) forms is different than when submitting a standard HTML form:

- When empty, no information is captured;
- If only one option is selected or if there is only one file informed, as the case may be, the information identifier will be the content of the HTML attribute `name`.
- If there are several options selected or if there is more than one file informed, as the case may be, the first data will have the value of the attribute `name` as an identifier, the others will be identified by the value of the attribute `name` followed by an index that represents your sequentially (`name_#`), as shown below:

|Name|Value|Identifier|
|:--:|:--:|:----------|
|fName|ItemA|`{fName: ItemA}`|
|fName|ItemB|`{fName_1: ItemB}`|
|fName|ItemC|`{fName_2: ItemC}`|

### signal

```js
wd(value).signal(title)
```
|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`title`|String|No|Defines the message title (default empty string).|

```js
let a = wd("Message content.");
a.signal("Message Title.");
```

![Image with the example of a message box using the method.](images/signal.png)


### toString

```js
wd(value).toString()
```
See [valueOf](#valueof) method.

### valueOf

```js
wd(value).valueOf()
```

Below is an informative table regarding the values returned referring to the [toString](#tostring) and valueOf methods.

|Type|Value|valueOf|toString|
|:--:|:---:|:-----:|:------:|
|undefined||`Infinity`|`"?"`|
|null||`0`|`""`|
|boolean|`true`|`1`|`"True"`|
|boolean|`false`|`0`|`"False"`|
|function||default function behavior|default function behavior|
|object||default object behavior|object JSON format|
|text||default string behavior|default string behavior|
|number||default number behavior|default number behavior|
|number|`Infinity`|default number behavior|"&#x002B;&#x221E;"|
|number|`-Infinity`|default number behavior|"&#x2212;&#x221E;"|
|time||`3600*HH + 60*MM + SS`|`"HH:MM:SS"`|
|data||`[Date Object].valueOf() / (24*60*60*1000)`|`"YYYY-MM-DD"`|
|array||array copy|array JSON format|
|dom||a copy of the array with the HTML elements|default array behavior|
|unknown||default behavior|default behavior|

```js
let a = wd("10:40");
a.toString(); /* returns "10:40:00" */
a.valueOf();  /* returns 38400 */
```

## Specific Objects

For types `null`, `undefined`, `function`, `boolean`, `object`, `regexp` and `unknown` there are no specific methods. For the others, see the modules below:

- [WD JS Array Tools](WD-JS-Array-Tools)
- [WD JS Date Tools](WD-JS-Date-Tools)
- [WD JS DOM Tools](WD-JS-DOM-Tools)
- [WD JS Number Tools](WD-JS-Number-Tools)
- [WD JS Text Tools](WD-JS-Text-Tools)
- [WD JS Time Tools](WD-JS-Time-Tools)
