# WD ATTR Page Tool

The reference for how the attribute works is in the following tools:

- [WD JS DOM Tools: page](WD-JS-DOM-Tools#page)

The attribute's target is the containing element itself, and the result influences the child elements.

The attribute has the same arguments as the reference tool, with the same properties.

For dynamic assignments, see:

- [data](WD-JS-DOM-Tools#data)
- [data-wd-data](WD-ATTR-Data-Tool)
- [nav](WD-JS-DOM-Tools#nav)
- [data-wd-nav](WD-ATTR-Nav-Tool)

```html
<ul data-wd-page="size{3}page{1}" >
	<li>Item 1</li>
	<li>Item 2</li>
	<li>Item 3</li>
	<li>Item 4</li>
	<li>Item 5</li>
	<li>Item 6</li>
	<li>Item 7</li>
	<li>Item 8</li>
	<li>Item 9</li>
	<li>Item 0</li>
</ul>
```
