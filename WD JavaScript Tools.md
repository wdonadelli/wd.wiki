# WD JavaScript Tools

This library module consists of a set of JavaScript tools implemented through methods and attributes that, depending on the nature of the element, return a given object with specific attributes and methods.

The toolset is called by the _wd_ function, a constant. This function receives an argument that will define the type of object to be returned and its respective tools linked to it. Its syntax is as follows:

```js
wd(value)
```

The value, depending on its nature, can be informed in the standard JavaScript format or in the form of a String with certain characteristics. Whitespace, in the case of Strings, at the beginning and at the end <u>will be ignored</u>.

For types _null_, _undefined_, _function_, _boolean_, _object_, _regexp_ and _unknown_ there are no specific methods. For the others, see the modules below:

- [WD JS Array Tools](WD-JS-Array-Tools)
- [WD JS Date Tools](WD-JS-Date-Tools)
- [WD JS DOM Tools](WD-JS-DOM-Tools)
- [WD JS Number Tools](WD-JS-Number-Tools)
- [WD JS Text Tools](WD-JS-Text-Tools)
- [WD JS Time Tools](WD-JS-Time-Tools)

To find the description of the tools presented in this section, it is recommended that you read the following topics:

- [Form](Form)
- [Tools: Shared](Tools#shared)
- [Tools: Static](Tools#static)
- [Types](Types)
- [Versioning Rules](WD-Release-Notes#project-versioning-rule)

## Shared Methods and Attributes

### finite

```js
wd(value).finite
```

```js
let a = wd("15/04/2010");
a.finite; /* returns false */
let b = wd("9:45 am");
b.finite; /* returns false */
let c = wd(" 45% ");
a.finite; /* returns true */
```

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

#### Callback Function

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

If the form is not validated (See [DOM:vform](WD-JS-DOM-Tools#vform)) or if a mistake is identified **prior** to sending the data, the method will return `false`, otherwise, `true`.

#### Data Package

The data packet to be sent in the request depends on the type of value informed.

The default behavior is to send the result of the [toString](#tostring) method as the data packet whose identifier will be the name "_value_".

If the method is of type `GET`, the data packet will be sent along with the file name followed by the value "_?value=data_", where _data_ is the data packet ([toString](#tostring)).

If the send method is `POST`, the data will be stored in a `FormData` object. If the browser does not support the quoted object, the data packet will be sent as in the GET method (see [DOM: form](WD-JS-DOM-Tools#form) method).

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

If the data type is `dom`, the information sent will be that available in HTML form elements (see [Form Section](Form)).

```html
<form>
	<input type="text" name="input1" value="value1" />
	<input type="text" id="input2"   value="value2" />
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


### test

```js
wd(value).test(types, ...)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`types`|String|Yes|Types to check.|

The possible values to check are:

|Value|Description|
|:----:|:---------|
|number|Test if the value is of type number.|
|+number|Tests whether the value is a positive number.|
|-number|Tests whether the value is a negative number.|
|zero|Tests if the value is zero.|
|infinity|Tests whether the absolute value is infinite.|
|+infinity|Tests whether the value is infinite and positive.|
|-infinity|Tests whether the value is infinite and negative.|
|integer|Tests whether the absolute value is an integer.|
|+integer|Tests whether the value is integer and positive.|
|-integer|Tests whether the value is integer and negative.|
|float|Tests whether the value is a non-integer number.|
|+float|Tests whether the value is a positive non-integer number.|
|-float|Tests whether the value is a negative non-integer number.|
|text|Test if the value is of type text.|
|+text|Tests whether the value is uppercase-only text.|
|-text|Tests if the value is lowercase text only.|
|date|Test if the value is of type date.|
|+date|Tests whether the value is a future date.|
|-date|Tests if the value is a past date.|
|time|Test if the value is of type time.|
|+time|Tests whether the value is a future tense.|
|-time|Tests whether the value is a past time.|
|boolean|Test if the value is of type boolean.|
|+boolean|Tests if the value is true.|
|-boolean|Tests if the value is false.|
|undefined|Test if the value is of type undefined.|
|null|Test if the value is of type null.|
|function|Test if the value is of type function.|
|object|Test if the value is of type object.|
|regexp|Test if the value is of type regular expression.|
|array|Test if the value is of type array.|
|dom|Test if the value is of type dom.|
|unknown|Test if the value is of type unknown.|


```js
let a = wd(-4.5);
a.test("-float"); /* returns true */
a.test("float", "zero");  /* returns true */
a.test("+float", "zero"); /* returns false */
let b = wd("Wd");
b.test("+text") /* returns false */
b.test("-text", "+text") /* returns false */
b.test("text", "-text", "+text") /* returns true */
let c = wd("8 WD 44.=_");
c.test("+text") /* returns true */

function dueDate(input) {
	let value = wd(input);
	if (!value.test("+date")) {
		console.log("Please provide a future date!");
		return false;
	}
	/* ... */
	return true;
}
```
### toString

```js
wd(value).toString()
```

See [Types: Values and Strings](Types#values-and-strings).

```js
let a = wd("10:40");
a.toString(); /* returns "10:40:00" */
```

### type

```js
wd(value).type
```

See [Types: type](Types#type).

```js
let a = wd("15/04/2010");
a.type;   /* returns "date" */
let b = wd("9:45 am");
b.type;   /* returns "time" */
let c = wd(" 45% ");
c.type;   /* returns "number" */
```

### valueOf

```js
wd(value).valueOf()
```

See [Types: Values and Strings](Types#values-and-strings).

```js
let a = wd("10:40");
a.valueOf();  /* returns 38400 */
```

## Static Methods and Attributes

### copy

```js
wd.copy(text)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`text`|Any|No|Information to be recorded in the clipboard.|

The _copy_ method is intended to record information to the clipboard. Returns false if the tool used does not exist and true otherwise.

**It only works upon user interaction!**

About the argument:

- if undefined, it will copy whatever is selected;
- if null, it will copy a blank String;
- if an HTML element, copy its content;
- if it is an array or object, it will copy in JSON format; or
- will copy what is informed.


### device

```js
wd.device
```

The values returned from _device_ attribute are:

|Value|Description|
|:---:|:----------|
|desktop|For screen sizes starting at 768px (`>= 768`).|
|tablet|For screen sizes from 600 to 767px (`>= 600 && < 768`).|
|phone|For screen sizes smaller than 600px (`< 600`).|

### lang

```js
wd.lang
```

Returns, for example, pt-BR, en-US...

### now

```js
wd.now
```

```js
wd.now;

/* It is similar to */
let current = new Date();
wd(current.toTimeString().split(" ")[0]));
/* only if the toTimeString method returns a String that starts with the format "HH:MM:SS " */
```

### Query Selector

```js
wd.$(css, root)
```

The _$_ method is a shortcut for specifying HTML elements via CSS selectors similar to the standard _querySelector_ method.

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`css`|CSS|Yes|CSS selector that identifies the HTML element.|
|`root`|DOM|No|Reference HTML element to search for child elements (default `document`).|

```js
wd.$("div");
/* It is similar to */
wd(document.querySelector("div"));
```

### Query Selector All

```js
wd.$$(css, root)
```

The _$$_ method is a shortcut for specifying HTML elements via CSS selectors similar to the standard _querySelectorAll_ method.

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`css`|CSS|Yes|CSS selector that identifies a set of HTML elements.|
|`root`|DOM|No|Reference HTML element to search for child elements (default `document`).|

```js
wd.$$("div");
/* It is similar to */
wd(document.querySelectorAll("div"));
```

### today

```js
wd.today
```

```js
wd.today;

/* It is similar to */
let current = new Date();
wd(current);
```

### url

```js
wd.url(name)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`name`|String|Yes|Defines the type of url information to be captured.|

The parameterized values of the `name` argument are:

|Value|Description|
|:---:|:----------|
|*|Returns the URL.|
|:|Returns the protocol of the URL (without the `:` character).|
|@|Returns the URL host.|
|$|Returns the URL hostname.|
|/|Returns the path within the URL (without the `/` character).|
|?|Returns the URL data (without the `?` character).|
|#|Returns the URL anchor (without the `#` character).|

The argument can also return the value of a specific URL data.

As an example, if the URL were _http://www.space.com:4097/page/a?date=2009-01-04&time=10:45:25#target_, we would get the following values when passing the indicated arguments:

```js
wd.url("*"); /* returns "http://space.com:4097/page/a/?date=2009-01-04&time=10:45:25#target" */
wd.url(":"); /* returns "http" */
wd.url("@"); /* returns "space.com:4097" */
wd.url("$"); /* returns "space.com" */
wd.url("/"); /* returns "page/a/" */
wd.url("?"); /* returns "date=2009-01-04&time=10:45:25" */
wd.url("#"); /* returns "target" */
wd.url("date"); /* returns "2009-01-04" */
wd.url("time"); /* returns "10:45:25" */
```
Any other value returns `null`.

### version

```js
wd.version
```

<s>Returns the library version according to [versioning rules](WD-Release-Notes#project-versioning-rule).</s>

Return the JavaScript library version.
