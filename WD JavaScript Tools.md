# WD JavaScript Tools

The **WD JavaScript Tools** consists of a JavaScript function that, depending on the type and content of the passed argument, returns an object with specific attributes and methods. Its syntax is as follows:

```js
wd(input)
```

The function returns an object whose attributes and methods depend on the value informed in the optional `input` argument, whose content must be a valid JavaScript value.

- [WD JS Generic Tools](WD-JS-Generic-Tool)
- [WD JS Array Tools](WD-JS-Array-Tool)
- [WD JS Date Tools](WD-JS-Date-Tool)
- [WD JS HTML Tools](WD-JS-HTML-Tool)
- [WD JS Number Tools](WD-JS-Number-Tool)
- [WD JS RegExp Tools](WD-JS-RegExp-Tool)
- [WD JS Text Tools](WD-JS-Text-Tool)
- [WD JS Time Tools](WD-JS-Time-Tool)

These objects inherit their basic characteristics from a common object that is invoked when the information passed in the argument does not fall into any of the categories mentioned. The following characteristics are shared:
type

It is an attribute that identifies the type of information passed on. The following values strings ​​can be returned:

    "array"
    "boolean"
    "date"
    "dom"
    "function"
    "null"
    "number"
    "object"
    "regexp"
    "text"
    "time"
    "undefined"

If the argument does not fit into any of the above categories, it returns the constructor name. And if there is no constructor, it will return "unknown".
Example

wd().type;
"undefined"

Tools

Is an attribute that returns a list of enumerable methods and attributes of the invoked object.
Example

wd().tools;
["send","tools","type"]

valueOf and toString

These are methods that return object comparison (valueOf) and text (toString) values. They may or may not accept arguments and return different types of values ​​depending on the type of object invoked. Inexisting specific value, its default value is the one defined by the browser.
Example
