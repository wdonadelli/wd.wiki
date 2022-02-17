# WD JavaScript Tools

This library module consists of a set of JavaScript tools implemented through methods and attributes that, depending on the nature of the element, return a given object with specific attributes and methods.

The toolset is called by the `wd` function, a constant. This function takes an argument that will define the object to be returned and the respective binding tools. Its syntax is as follows:

```js
wd(value)
```

## WD Static Methods and Properties

The `wd` function has the following static properties of type "getter":

|Properties|Type|Description|
|:---------|:--:|:----------|
|`wd.version`|Getter|Returns the library version identifier.|
|`wd.lang`|Getter|Returns the language defined on the page or by the browser.|
|`wd.today`|Getter|Returns an object of type "date" whose value is the current date.|
|`wd.now`|Getter|Returns an object of type "time" whose value is the current time.|
|`wd.$(css, root = document)`|Method|Returns the equivalent of `wd(root.querySelector(css))`.|
|`wd.$$(css, root = document)`|Method|Returns the equivalent of `wd(root.querySelectorAll(css))`.|

## Inherited Methods and Attributes

Below are the methods and attributes common to all objects, regardless of the element informed in the argument.

### type

```js
wd(value).type
```

The `type` attribute returns the nature of the element given in the argument in string format.

The argument, depending on its nature, can be informed in the standard JavaScript format or in the form of a String with certain characteristics. Whitespace, in the case of Strings, at the beginning and at the end <u>will be ignored</u>.

Below is a table informing the existing types:

|Description|Type|Example|
|:----------|:--:|:-----:|
|JavaScript null value|null||
|Empty string|null|`""`|
|String with blank characters|null|`"   "`|
|JavaScript undefined value|undefined||
|Javascript boolean value|boolean||
|Javascript Boolean object|boolean||
|JavaScript instance of HTMLElement object|dom||
|JavaScript instance of SVGElement object|dom||
|JavaScript instance of NodeList object|dom||
|JavaScript instance of HTMLCollection object|dom||
|JavaScript instance of HTMLAllCollection object|dom||
|JavaScript instance of HTMLOptionsCollection object|dom||
|JavaScript instance of HTMLFormControlsCollection object|dom||
|Javascript functions|function||
|Javascript Function object|function||
|Javascript RegExp object|regexp||
|Javascript Array object|array||
|Javascript Object object|object||
|Javascript Date object|date||
|String in date format: DD/MM/YYYY|date|`"15/04/2010"`|
|String in date format: MM.DD.YYYY|date|`"04.15.2010"`|
|String in date format: YYYY-MM-DD|date|`"2010-04-15"`|
|String in time format: HH:MM AMPM|time|`"9:45pm"`, `"09:45 AM"`|
|String in time format: HH:MM:SS|time|`"9:45"`, `"09:45"`, `"24:45:00"`, `"00:45"`|
|Javascript number value, except NaN|number||
|Javascript Number object, except NaN;|number||
|String in number format, except NaN and Infinity|number|`"1"`, `"-3e10"`, `".45"`|
|String in factorial format|number|`"1!"`, `"3!"`|
|String in percentage format|number|`"-4.56%"`, `"3.4e-2%"`|
|Javascript string value that doesn't fit into other types.|text||
|Javascript String object that doesn't fit into other types.|text||
|Types not previously specified|unknown||

### valueOf

```js
wd(value).valueOf()
```

Method that returns the numeric representation of the element (see [toString](#tostring) method):

### toString

```js
wd(value).toString()
```

Method that returns the textual representation of the element.

Below is an informative table regarding the values returned referring to the `toString` and [valueOf](#valueof) methods.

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
|number|`Infinity`|default number behavior|`\"&#x002B;&#x221E;\"`|
|number|`-Infinity`|default number behavior|`\"&#x2212;&#x221E;\"`|
|time||`3600*HH + 60*MM + SS`|`"HH:MM:SS"`|
|data||`[Date Object].valueOf() / (24*60*60*1000)`|`"YYYY-MM-DD"`|
|array||array copy|array JSON format|
|dom||a copy of the array with the HTML elements|default array behavior|
|unknown||default behavior|default behavior|

### send

```js
wd(value).send(action, callback, method, async)
```

Tool to execute web requests. Returns the object itself.

|Argument|JS Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`action`|String|Yes|Defines the path/file for sending information.|
|`callback`|Function|No|Defines the function to be performed during the request (default: `null`).|
|`method`|String|No|Defines the type of request to be made (default: `"POST"`).|
|`async`|Boolean|No|Defines whether the request will be asynchronous (default: `true`).|

The `callback` function accepts an argument that will receive the status of the request, an object with the following characteristics:

|Name|JS Type|Type|Description|
|:--:|:---:|:--:|:----------|
|`closed`|Boolean|Value|Informs if the request has already been closed.|
|`status`|String|Value|Informs the status of the request.|
|`total`|Number|Value|Informs the total size (bytes) of the request, if available|
|`loaded`|Number|Value|Informs the partial size (bytes) of the request, if available.|
|`request`|Object|Value|Returns the request's constructor object (`XMLHttpRequest`).|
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
wd(value).send(
	"MyFile.php",
	function(x) {
		if (x.close)
			console.log(x.text);
	},
	"GET"
)
```

The information to be sent depends on the content of the `value` argument of the `wd` function:

If the data type is `dom`, the information sent will be that available in the HTML form elements that have the `name` attribute defined.

If the send method is `POST`, the data will be stored in a `FormData` object. If the browser does not support the mentioned object, the information will be obtained in the form of textual serialization (`"key1=value1&key2=value2 ..."`), in the same way when the method is `GET`.

**Note**: The behavior is slightly different than when submitting a standard HTML form. For `select` and `file` (`input`) elements, when empty, no information is captured. If there is multiple information, the first value will be assigned to the original `name` attribute. For the following information, values will be assigned to the name followed by an index representing the sequence of information (`"name=value01&name_1=value02&name_2=value03..."`)

If the data type is `number`, the information sent will be that provided by the `valueOf` method.

For the other types of data, the information sent will be that provided by the `toString` method.

The information sent will be in the form of an attribute/value pair `{"value": data}` (POST/FormData) or `"value=data"`.

### signal

```js
wd(value).signal(title)
```

Emits a temporary message on the screen with the content of the `value` argument.

|Argument|JS Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`title`|String|No|Defines the message title (default empty).|

### notify

```js
wd(value).notify(title)
```

It works the same as the [signal](#signal) method, but issues a notification to the user. If the browser does not contemplate such a task, the [signal](#signal) method is called.

### finite

```js
wd(value).finite
```

Attribute (getter) that returns `true` if the `value` argument is a number other than infinity.

## Specific Methods and Attributes

For types `null`, `undefined`, `function`, `boolean`, `object`, `regexp` and `unknown` there are no specific methods. For the others, see the modules below:

- [WD JS Array Tools](WD-JS-Array-Tools)
- [WD JS Date Tools](WD-JS-Date-Tools)
- [WD JS DOM Tools](WD-JS-DOM-Tools)
- [WD JS Number Tools](WD-JS-Number-Tools)
- [WD JS RegExp Tools](WD-JS-RegExp-Tools)
- [WD JS Text Tools](WD-JS-Text-Tools)
- [WD JS Time Tools](WD-JS-Time-Tools)
