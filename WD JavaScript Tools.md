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
|function||default behavior|default behavior|
|object||default behavior|JSON format|
|text||default behavior|default behavior|
|number||default behavior|default behavior|
|number|`Infinity`|&#x002B;&#x221E;|default behavior|
|number|`-Infinity`|&#x2212;&#x221E;|default behavior|
|time||`3600*HH + 60*MM + SS`|`"HH:MM:SS"`|
|data||`[Date Object].valueOf() / (24*60*60*1000)`|`"YYYY-MM-DD"`|
|array||array copy|array JSON format|
|dom||a copy of the array with the HTML elements|default array behavior|
|unknown||default behavior|default behavior|




For organizational purposes, the tool categories have been defined according to the returned object as follows:

- [WD JS Shared Tools](WD-JS-Shared-Tools)
- [WD JS Array Tools](WD-JS-Array-Tools)
- [WD JS Date Tools](WD-JS-Date-Tools)
- [WD JS DOM Tools](WD-JS-DOM-Tools)
- [WD JS Number Tools](WD-JS-Number-Tools)
- [WD JS RegExp Tools](WD-JS-RegExp-Tools)
- [WD JS Text Tools](WD-JS-Text-Tools)
- [WD JS Time Tools](WD-JS-Time-Tools)
