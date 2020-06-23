# WD JS DOM Tools

This object is returned in cases where the value of the `input` argument corresponds to a DOM element or a list of those elements. The `type` attribute returns "dom".

The following primitive values ​​define the object:

- document
- window
- HTMLElement
- NodeList
- HTMLCollection
- HTMLAllCollection
- HTMLFormControlsCollection


#### self-return

Some methods of the object return themselves, so you can apply them in sequence.

#### querySelectorAll

There is a shortcut to using the querySelectorAll method. To do this, use the wd$ function:

```js
wd$(css, root);
```

The `css` argument must be a CSS selector and the `root` argument (optional) must be a parent element, its default value is `document`.

**Example**

the two procedures below produce the same effect:

```js
/* First procedure: */
var query = document.querySelectorAll("input");
var myObject1 = wd(query);

/* Second procedure: */
var myObject2 = wd$("input");
```

## Attributes

### <u>f</u>orm

It is an attribute that captures the values ​​of the form fields and serializes them, as long as it contains the name attribute, returning a string in the format `"key1=value1&key2=value2 ..."`.

### <u>F</u>orm

It is an attribute that captures the values ​​of the form fields and serializes them, as long as it contains the name attribute, returning a FormData object.

### items

It is an attributes that returns the number of elements contained in the set.

## Methods

### action


```js
action()
```

### class

```js

```

### data

```js

```

### filter

```js

```

### getStyle

It is a method that returns the computed style of the element.

```js
getStyle(css)
```

`css`: It is the name of the style attribute to search. The function return is an array whose items correspond to the values ​​of the attribute indicated in the argument for each element. It does not have self-return behavior.

### handler

It is a method that sets triggers for events to elements defined in the input. **Returns the object itself**.

```js
handler(input, remove)
```

`input`: It is the object that indicates the events (keys) and respective triggers/methods (values). Event names are not case sensitive and may or may not be prefixed with "on". If there is more than one method to be set on the trigger, then the methods must be entered in arrays.

`remove`: If true, the methods entered will be removed from the events.

**Note**: there was a change in behavior in the method compared to the original version.

### item

It is a method that returns the element contained in the element set from its numeric reference information.

```js
item(index)
```

`index`: (optional) It is a argument that indicates the element to return. If the number is less than zero, returns the element from the last element (-1 returns the last, -2 the second to last, and so on). If the value is not numeric, returns an array with all elements.

### load

It is a method that loads HTML text content into the element similar to the innerHTML attribute. **Returns the object itself**.

```js
load(html)
```

`html`: (optional) It's HTML content.

### page

```js

```

### repeat

It is a method that clones the children of an HTML element from an **array of objects** whose keys indicate the reference and the respective value, the information to be replaced. Cloning will be performed if "model child elements" are defined. The number of clones will be equal to the number of items in the matrix and the reference in the child elements must be enclosed in double keys as follows: `{{key}}`. **Returns the object itself**.

```js
repeat(array)
```

`array`: (optional) It is the array of objects.

### run

```js

```

### sort

```js

```

### style

```js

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

## [Examples](https://wdonadelli.github.io/wd/examples/wd_js_dom_tools.html)
