# WD ATTR Sort Tool

The reference for how the attribute works is in the following tools:

- [WD JS DOM Tools: sort](WD-JS-DOM-Tools#sort)

The attribute's target is the containing element itself, and the result influences the child elements.

The attribute has the same arguments as the reference tool, with the same properties.

For dynamic assignments, see:

- [data](WD-JS-DOM-Tools#data)
- [data-wd-data](WD-ATTR-Data-Tool)


```html
<!-- Ascending order -->
<ul data-wd-sort="order{1}" >
	<li>Item 3</li>
	<li>Item 1</li>
	<li>Item 5</li>
	<li>Item 4</li>
	<li>Item 2</li>
</ul>

<!-- Descending order -->
<ul data-wd-sort="order{-1}" >
	<li>Item 3</li>
	<li>Item 1</li>
	<li>Item 5</li>
	<li>Item 4</li>
	<li>Item 2</li>
</ul>

<!-- Sorting the "div" elements with reference to the content of the second "span" element group -->
<section data-wd-sort="order{1}col{1}" >
	<div>
		<span>C</span><span>A</span><span>B</span>
	</div>
	<div>
		<span>B</span><span>C</span><span>A</span>
	</div>
	<div>
		<span>A</span><span>B</span><span>C</span>
	</div>
</section>
```
