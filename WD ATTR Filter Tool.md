# WD ATTR Filter Tool

The reference for how the attribute works is in the following tools:

- [WD JS DOM Tools: filter](WD-JS-DOM-Tools#filter)

The tool's targets are the elements identified in the tool and their effects are applied to the children of those targets.

The element holding the attribute must be an editable element, such as a form field (_input_, _textarea_) or element with active `contentEditable` attribute.

The attribute has the following arguments:

|Name|Type|Mandatory|Description|
|:--:|:--:|:-------:|:----------|
|chars|Integer|No|See the [chars](WD-JS-DOM-Tools#filter) argument in the _filter_ method.|
|$ or $$|CSS|True|Defines the tool's targets.|

To search for content using a regular expression, just use the _JavaScript_ writing pattern, that is, the expression must be between the slashes `/`. The argument `i` is accepted to ignore cases (`/regexp/i`).


```html
<div>
	<label>Search</label>
	<br>
	<input type="search" data-wd-filter="${#list1}" />
</div>

<ul id="list1">
	<li>Mario</li>
	<li>Mary</li>
	<li>Paul</li>
	<li>Lucas</li>
	<li>Maria</li>
	<li>Alfred</li>
	<li>Lisa</li>
</ul>

<div>
	<label>Search Search (enter at least 2 characters)</label>
	<br>
	<input type="search" data-wd-filter="chars{-2}${#list2}" />
</div>

<ul id="list2">
	<li>Mario</li>
	<li>Mary</li>
	<li>Paul</li>
	<li>Lucas</li>
	<li>Maria</li>
	<li>Alfred</li>
	<li>Lisa</li>
</ul>
```
