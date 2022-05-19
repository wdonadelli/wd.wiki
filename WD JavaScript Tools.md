# WD JavaScript Tools

This library module consists of a set of JavaScript tools implemented through methods and attributes that, depending on the nature of the element, return a given object with specific attributes and methods.

The toolset is called by the `wd` function, a constant. This function receives an argument that will define the type of object to be returned and its respective tools linked to it. Its syntax is as follows:

```js
wd(value)
```

The value, depending on its nature, can be informed in the standard JavaScript format or in the form of a String with certain characteristics. Whitespace, in the case of Strings, at the beginning and at the end <u>will be ignored</u>.

### Sections

- [Static Attributes](#static-attributes): _Static attributes of the "wd" function._
- [Static Methods](#static-methods): _Static methods of the "wd" function._
- [Shared Attributes](#shared-attributes): _Attributes shared by all value types._
- [Shared Methods](#shared-methods): _Methods shared by all value types._
- [Specific Objects](#specific-objects): _Objects that handle specific values._

## Static Attributes

|Name|Returns|Type|Description|
|:--:|:-----:|:--:|:----------|
|`device`|String|Getter|Returns the device type according to the screen size.|
|`lang`|String|Getter|Returns the language defined on the page or by the browser ([ISO 3166](https://www.iso.org/iso-3166-country-codes.html) [ISO 639](https://www.iso.org/iso-639-language-codes.html)).|
|`now`|Object|Getter|Returns an object of type [time](WD-JS-Time-Tools) whose value is the current time.|
|`today`|Object|Getter|Returns an object of type [date](WD-JS-Date-Tools) whose value is the current date.|
|`version`|String|Getter|Returns the library version identifier.|

The values returned from `device` are:

|Value|Description|
|:---:|:----------|
|desktop|For screen sizes starting at 768px (`>= 768`).|
|tablet|For screen sizes from 600 to 767px (`>= 600 && < 768`).|
|phone|For screen sizes smaller than 600px (`< 600`).|


```js
wd.lang;  /* returns, for example, pt-BR, en-US... */

wd.device; /* return phone, desktop or tablet (Depends on screen size) */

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
|[url](#url)|String/Null|Function|Returns URL information.|

### Query Selector

The `$`and `$$` methods are shortcuts for specifying HTML elements via CSS selectors similar to the standart `querySelector` and `querySelectorAll` methods.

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

## Shared Attributes

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:----------|
|`type`|String|Getter|Returns the nature of the value (see [Types](Types#type)).|
|`finite`|Boolean|Getter|Returns `true` if the argument is a number other than infinity, otherwise `false`.|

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

If the form is not validated (See [vform](WD-JS-DOM-Tools#vform) and [mask](WD-JS-Text-Tools#mask)) or if a mistake is identified **prior** to sending the data, the method will return `false`, otherwise, `true`.

#### Data Package

The data packet to be sent in the request depends on the type of value informed.

The default behavior is to send the result of the [toString](#tostring) method as the data packet whose identifier will be the name "_value_".

If the method is of type `GET`, the data packet will be sent along with the file name followed by the value "_?value=data_", where _data_ is the data packet ([toString](#tostring)).

If the send method is `POST`, the data will be stored in a `FormData` object. If the browser does not support the quoted object, the data packet will be sent as in the GET method (see [form](WD-JS-DOM-Tools#form)).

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

If the data type is `dom`, the information sent will be that available in HTML form elements (see [Form Elements](Form)).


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


### toString

```js
wd(value).toString()
```

See [Types](Types#values-and-strings).

```js
let a = wd("10:40");
a.toString(); /* returns "10:40:00" */
```


### valueOf

```js
wd(value).valueOf()
```

See [Types](Types#values-and-strings).


```js
let a = wd("10:40");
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
