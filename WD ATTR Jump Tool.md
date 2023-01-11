# WD ATTR Jump Tool

The reference for how the attribute works is in the following tools:

- [WD JS DOM Tools: jump](WD-JS-DOM-Tools#jump)

The target of the attribute is the element itself, and the result influences its parenting.

The attribute has the following arguments:

|Name|Type|Mandatory|Description|
|:--:|:--:|:-------:|:----------|
|$ or $$|CSS|Yes|List of parent containers that will take turns parenting the element.|


```html
<h4>List 1</h4>

<ul id="ul1">
	<li>Item</li>
	<li data-wd-jump="$${#ul1, #ul2}" class="wd-bg-blue">Click Me!</li>
	<li>Item</li>
	<li>Item</li>
</ul>

<h4>List 2</h4>

<ul id="ul2">
	<li>Item</li>
	<li>Item</li>
	<li>Item</li>
</ul>
```
