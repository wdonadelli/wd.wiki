# WD JS Text Tools

This object is returned in cases where the value of the `input` argument corresponds to a text value. The `type` attribute returns "text".

To be considered as text type, the input value must be a String that does not meet the criteria for defining date, time, number or null (A String without a printable character is considered a null value).

## Attributes

### camel

It is an attribute that returns textual content in "camelCase" format.

### clear

It is an attribute that returns the textual content without accents of the alphabet.

### dash

It is an attribute that returns textual content in "dash" case format (separated by a dash).

### lower

It is an attribute that returns textual content in lower case.

### path

It is an attribute that returns true if the entered text matches an accessible file or path.

**Note¹**: If the name or address consists only of numbers (not advisable), enter an apostrophe in front of the text, that character will be disregarded.

**Note²**: it is suggested to use the [`send`](wd-js-shared-tools#send) method.

### title

It is an attribute that returns textual content in title case (the first letter of each word will be capitalized).

### trim

It is an attribute that returns textual content without unnecessary whitespace.

### upper

It is an attribute that returns textual content in upper case.

## Methods

### force

The method promotes the alteration of the internal content of the object through its attributes. Returns the new content value.

```js
force(attr...)
```

`attr`: Variable argument that accepts the strings "title", "upper", "lower", "trim" and "clear" that represent the object's attributes (See the `change` attribute of the [`replace`](#replace) method).

### message

The method displays a message box with the content of the "input" argument. It only works after the page loads and accepts HTML characters. The message is open for 6.5 seconds, to close it manually just click on the box.

```js
message(type, time)
```

`type`: (opicional) Accepts the values ​​(string) "alert", "info", "ok", "error" and defines the color of the text to be displayed in the message box.

`time`: (opicional) Time, in seconds, of message duration (default 6.5s). If the value is infinite or less than or equal to zero, the message will not close automatically, making it necessary to click on the element.


### replace

It is a method that replaces occurrences in the text with new information. **All** identical elements located in the text will be replaced and the new content will be returned.

```js
replace(oldValue, newValue, change)
```

`oldValue`: (opcional) value to be replaced, if it is null or undefined it will assume an empty string.

`newValue`: (opcional) substitution value, if it is null or undefined it will assume an empty string.

`change`: (opcional) if true, it will also change the content of the object **without changing its type**.

### request

It is a method that works in a similar way to the [`send`](wd-js-shared-tools#send) method, however the response only occurs after the end of the request.

The method returns an object containing the `post` and `get` methods, which define how to make the request.

```js
request(callback, time)
```

`callback`: (optional) It works in a similar way to the tribute of the same name of the [`send`](wd-js-shared-tools#send) method as well as the function argument that receives the same object plus the Boolean `error` attribute, which indicates the success of the request.

`time`: (optional) Indicates the maximum waiting time for the request (in seconds). After this time, the request is aborted.

The method will only be executed if one of the returned methods is executed:

```js
/* POST */
request(callback, time).post()
/* GET */
request(callback, time).get()
```
Use the expression "$(CSS Selector)" after the question mark ("?") of the path so that the data of the elements of the specified form, by name attribute, are captured automatically, as if the form had been submitted. See WDdom.form for more details.

It is possible to capture the values ​​of form fields from the CSS selectors that represent them added after the question mark the following expression:

```js
${CSS Selector}
```

**Example**:

```js
wd("target.php?${input, textarea}").request(callback, time).get();
```

**Note¹**: see [`path`](#path) attribute.

**Note²**: it is suggested to use the [`send`](wd-js-shared-tools#send) method.

### toString

The method returns the default value of the browser.

```js
toString()
```

### valueOf

The method returns the default value of the browser.

```js
valueOf()
```

## [Examples](https://wdonadelli.github.io/wd/examples/wd_js_text_tools.html)
