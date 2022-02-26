# WD JavaScript Tools

This library module consists of a set of JavaScript tools implemented through methods and attributes that, depending on the nature of the element, return a given object with specific attributes and methods.

The toolset is called by the `wd` function, a constant. This function takes an argument that will define the object to be returned and the respective binding tools. Its syntax is as follows:

```js
wd(value)
```

## WD Static Attributes

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|`version`|String|Getter|Returns the library version identifier.|
|`lang`|String|Getter|Returns the language defined on the page or by the browser ([ISO 3166](https://www.iso.org/iso-3166-country-codes.html) [ISO 639](https://www.iso.org/iso-639-language-codes.html)).|
|`today`|Object|Getter|Returns an object of type [date](WD-JS-Date-Tools) whose value is the current date.|
|`now`|Object|Getter|Returns an object of type [time](WD-JS-Time-Tools) whose value is the current time.|

```js
wd.lang; /* returns, for example, pt-BR, en-US... */
```

## WD Static Methods

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:----------|
|[$](#S)|Object|Function|Returns an object of type [DOM](WD-JS-DOM-Tools) referencing an HTML element identified by a CSS selector.|
|[$$](#SS)|Object|Function|Returns an object of type [DOM](WD-JS-DOM-Tools) referencing a set of HTML elements identified by a CSS selector.|

### <span id="S">$</span>

```js
wd.$(css, root)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`css`|String|Yes|CSS selector that identifies the HTML element.|
|`root`|DOM|No|Reference HTML element to search for child elements (default `document`).|

```js
wd.$("div");
/* It is similar to */
wd(document.querySelector("div"));
```

### <span id="SS">$$</span>

```js
wd.$$(css, root)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`css`|String|Yes|CSS selector that identifies a set of HTML elements.|
|`root`|DOM|No|Reference HTML element to search for child elements (default `document`).|

```js
wd.$$("div");
/* It is similar to */
wd(document.querySelectorAll("div"));
```

## Inherited Attributes

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:----------|
|`type`|String|Getter|Returns the nature of the value.|
|`finite`|Boolean|Getter|Returns `true` if the argument is a number other than infinity, otherwise `false`.|

The value, depending on its nature, can be informed in the standard JavaScript format or in the form of a String with certain characteristics. Whitespace, in the case of Strings, at the beginning and at the end <u>will be ignored</u>.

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

## Inherited Methods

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


Returns `true` if no errors were detected until sending the request, otherwise false.


```js
wd(value).send(
	"MyFile.php",
	function(x) {
		if (x.close)
			console.log(x.text);
	},
	"GET"
)
```

The information to be sent depends on the content of the `value` argument of the `wd` function.

If the data type is `"dom"`, the information sent will be that available in the HTML form elements that have the `name` attribute defined.

If the send method is `POST`, the data will be stored in a `FormData` object. If the browser does not support the mentioned object, the information will be obtained in the form of textual serialization (`"key1=value1&key2=value2&..."`), in the same way when the method is `GET`.

**Note**: The behavior is slightly different than when submitting a standard HTML form. For `select` and `file` (`input`) elements, when empty, no information is captured. If there is multiple information, the first value will be assigned to the original `name` attribute. For the following information, values will be assigned to the name followed by an index representing the sequence of information (`"name=value01&name_1=value02&name_2=value03..."`)

If the data type is `number`, the information sent will be that provided by the `valueOf` method. For the other types of data, the information sent will be that provided by the `toString` method.

The information sent will be in the form of an name/value pair `{"value": data}` (POST/FormData) or `"value=data"`.

### signal

```js
wd(value).signal(title)
```
|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`title`|String|No|Defines the message title (default empty string).|

```js
let a = wd("Message content.");
a.notify("Message Title.");
```

### toString

```js
wd(value).toString()
```

Below is an informative table regarding the values returned referring to the toString and [valueOf](#valueof) methods.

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

### valueOf

```js
wd(value).valueOf()
```

See [toString](#tostring)) method.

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
