# WD ATTR Data Tool

The reference for how the attribute works is in the following tools:

- [WD JS DOM Tools: data](WD-JS-DOM-Tools#data)

The tool's target is the elements identified in it and, if not defined, it will be applied to the element that contains it.

The attribute arguments, in addition to the `$$` or `$` CSS selectors that define the target element, represent the key of the `dataset` attribute to be defined.

For example, to define the attribute `data-wd-slide` with the value equal to `1000`, proceed as follows:

```html
<tag data-wd-data="wdSlide{1000}"></tag>
<!-- or -->
<tag data-wd-data="wd-slide{1000}"></tag>
```

To remove the attribute, just set the value to _null_ (`data-wd-data="wdSlide{null}"`).

This attribute has **important** use in the dynamic definition of other tools in the library.

For example, to create a dynamic list orderer using buttons, proceed as follows:

```html
<ul id="list" >
	<li>Item 3</li>
	<li>Item 1</li>
	<li>Item 5</li>
	<li>Item 4</li>
	<li>Item 2</li>
</ul>

<!-- Sort ascending (data-wd-sort="order{1}"): -->
<button type="button" data-wd-data="wdSort{order{1}}${#list}">Ascending</button>

<!-- Sort descending (data-wd-sort="order{-1}"): -->
<button type="button" data-wd-data="wdSort{order{-1}}${#list}">Descending</button>
```
