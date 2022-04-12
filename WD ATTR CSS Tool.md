# WD ATTR CSS Tool

The reference for how the attribute works is in the following tools:

- [WD JS DOM Tools: css](WD-JS-DOM-Tools#css)

The tool's targets is the elements identified in it and, if not defined, it will be applied to the element that contains it.

The attribute has the following arguments:

|Name|Type|Mandatory|Description|
|:--:|:--:|:-------:|:----------|
|add|String|No|See [css](WD-JS-DOM-Tools#css).|
|tgl|String|No|See [css](WD-JS-DOM-Tools#css).|
|del|String|No|See [css](WD-JS-DOM-Tools#css).|
|rpl|String|No|See [css](WD-JS-DOM-Tools#css).|
|$ or $$|CSS|No|Defines the tool's targets.|

To clear the content of the class attribute, just do not inform the definition arguments (`add` `tgl` `del` `rpl`).


```html
<!-- Adding class values to div elements -->
<button type="button" data-wd-css="add{css1 css2}$${div}" >Set DIV</button>

<!-- Removing class values from a specific element -->
<button type="button" data-wd-css="del{css2}${#myElement}" >Unset myElement</button>

<!-- Toggling class values of the element itself -->
<button type="button" data-wd-css="tgl{css1}" >Toggle Me</button>

<!-- multiple configuration -->
<button type="button" data-wd-css="add{css1 css2}del{css3}$${div}" >Set DIV</button>

<!-- miscellaneous configuration -->
<button type="button"
	data-wd-css="add{css1 css2}del{css3}$${div}&tgl{css3}$${section}"
>Set DIV and SECTION</button>
```
