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

**Note**: The behavior is slightly different from that applied to a form when submitting it. For the elements `select` and `file` (_input_), when empty, no information is captured. If there is multiple information, the first value will be assigned to its original `name` attribute. For the following information, the values ​​will be assigned to the name followed by an index that represents the sequence of the information:

```js
name=value01&name_1=value02&value_2=value03...
```

### <u>F</u>orm

It is an attribute that captures the values ​​of the form fields and serializes them, as long as it contains the name attribute, returning a FormData object. If the browser does not include the FormData object, the [`form`](#form) attribute will be returned.

**Note**: The [`form`](#form) attribute note applies.

### items

It is an attributes that returns the number of elements contained in the set.

## Methods

### action

It is a method that defines actions for the element. **Returns the object itself**.

```js
action(act)
```

`act`: It is a string that represents the behavior to be applied to the element, as shown below:

- _open_: If the element contains the open attribute, it will be set to true. Otherwise, the wd-open class will be added to the element becoming dependent on the style sheet.
- _close_: If the element contains the open attribute, it will be set to false. Otherwise, the wd-open class, if any, will be removed from the element.
- _toggle-open_: Toggles between "open" and "close".
- _tab_: Displays only the element informed, your brothers will be hidden.
- _del_: Removes the element from DOM.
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

### class

It is a method that manipulates the `class` attribute. **Returns the object itself**.

```js
class(list)
```

`list`: It is an object that accepts three keys: "add", "del" and "toggle", executed in this order. The key values ​​are strings that represent the value to be added, removed, or toggled, respectively. If there are more than one attribute to set, the values ​​must be separated by white space. If the value is null the value of the class attribute will be empty.

### data

It is a method that that manipulates the data attribute. **Returns the object itself**.

```js
data(list)
```

`list`: It is an object whose keys and values ​​represent the names of the attributes and their values, respectively. Composite attributes can be represented by dashes or camelCase. If the key's value is null, the attribute's value is removed from the element and if the argument is null, all keys in the "dataset" attribute are cleared.

### filter

It is a method that that displays only child elements that display the textual content entered in the argument. **Returns the object itself**.

```js
filter(text, min, show)
```

`text`: It is the text to be located in the element.

`min`: (optional) It is the minimum number of characters for the method to be executed. The default value is zero.

`show`: (optional) It is a Boolean value and defines whether the elements to be found will be displayed as long as the minimum number of characters is not reached. The default value is true.

### getStyle

It is a method that returns an array with the style of the component elements of the object. To know the requested style of a certain element, it is necessary to reference it by the array index.

```js
getStyle(css)
```

`css`: It is the name of the style attribute to search. The function return is an array whose items correspond to the values ​​of the attribute indicated in the argument for each element. It does not have self-return behavior.

### handler

It is a method that sets triggers for events to elements defined in the input. **Returns the object itself**.

**Note**: see [trigger](#trigger) method.

```js
handler(input, remove)
```

`input`: It is the object that indicates the events (keys) and respective triggers/methods (values). Event names are not case sensitive and may or may not be prefixed with "on". If there is more than one method to be set on the trigger, then the methods must be entered in arrays.

`remove`: (optional) If true, the methods entered will be removed from the events.

**Note**: there was a change in behavior in the method compared to the initial version (v2).

### item

It is a method that returns the element contained in the element set from its numeric reference information.

```js
item(index)
```

`index`: (optional) It is a argument that indicates the element to return. The elements are organized as a list, each index in the list has a respective element. The operation of the method is similar to the method of the same name as the [WD JS Array Tools](wd-js-array-tools#item). The default value is zero.

### load

It is a method that loads HTML text content into the element similar to the innerHTML attribute. **Returns the object itself**.

```js
load(html)
```

`html`: (optional) It's HTML content.

### page

It is a method that divides the child elements into defined quantity groups and display a given group, leaving the others inhibited.  **Returns the object itself**.

```js
page(page, size)
```

`page`: It is a integer that indicates the group to be displayed. Zero indicates the first group, 1 the second group, -1 the last group, -2 the penultimate group, and so on. If the reported value exceeds the number of groups, the threshold group is displayed, that is, the first or last group, as the case may be.

`size`: It is Integer that indicates the size of each group. If the number is greater than zero and less than or equal to one, the size of the group will be defined by percentage.

### repeat

It is a method that clones the children of an HTML element from an **array of objects** whose keys indicate the reference and the respective value, the information to be replaced. Cloning will be performed if "model child elements" are defined. The number of clones will be equal to the number of items in the matrix and the reference in the child elements must be enclosed in double keys as follows: `{{key}}`. **Returns the object itself**.

```js
repeat(array)
```

`array`: (optional) It is the array of objects.

### run

It is a method that runs through all the elements of the object and executes a specified script. **Returns the object itself**.

```js
run(method)
```

`method`: The argument is the function to be performed for each element of the object. The function accepts an argument that will reference the elements individually.

### sort

It is a method that sorts the child elements in ascending or descending order. **Returns the object itself**.

```js
sort(order, col)
```

`order`: (optional) It is the number that indicates the order. If less than zero, decreasing, otherwise increasing. The default value is 1.

`col`: (optional) It is a positive integer indicating the column to use as a reference to define the sort order. If the child elements to be sorted also have children (columns), you can use these elements as a parameter for sorting (for example, td elements, children of tr, from a table). The value starts at zero (first child) and cannot be greater than the number of children of the element to be sorted.

### style

It is a method that manipulates the style attribute. **Returns the object itself**.

```js
style(list)
```

`list`: It is an object whose keys and values ​​represent, respectively, CSS attributes and values. Keys can be in CSS or camelCase style. If the value is null the value of the style attribute will be empty. If the attribute does not exist, it can be ignored.

### toString

It is a method that returns the browser default value.

```js
toString()
```

### trigger

It is a method that sets triggers for events to elements defined in the input.

```js
trigger(remove)
```

`remove`: (optional) If true, the methods entered will be removed from the events.

The method returns an object whose key names (methods) represent the name of the event (without the "on" prefix) to be fired. Each object key requires an argument that corresponds to the function (`callback`) to be performed when triggering the event.

```js
trigger().event(callback)
```

When executing a method, the same object with the triggers is returned, allowing the execution of chain methods, as shown below:

```js
trigger().event¹(callback¹).event²(callback²)...
```

### valueOf

It is a method that returns an array of the reported elements.

```js
valueOf()
```

## [Examples](https://wdonadelli.github.io/wd/examples/wd_js_dom_tools.html)
