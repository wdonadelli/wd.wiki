# WD ATTR Mask Tool

The reference for how the attribute works is in the following tools:

- [WD JS Text Tools: mask](WD-JS-Text-Tools#mask)

The target of the attribute is the element that contains it and the result influences its textual content.

The attribute has the following arguments:

|Name|Type|Mandatory|Description|
|:--:|:--:|:-------:|:----------|
|model|String|Yes|Special characters that define the mask to be verified.|
|call|String|No|See [callback](WD-JS-Text-Tools#mask) argument.|
|msg|String|No|Message to be displayed if the mask fails.|

The check function, whose name will be given in the `call` argument, must be within the scope of `window` to be located.

The error message (`msg` argument) will only occur in form fields.

The tool has some special values (shortcuts) that define and check certain conditions. In addition to the textual format, the shortcut will also check its value, if applicable. The following values are possible (inform in the `model` argument):

|Shortcut|Mask|Check|
|:------:|:--:|:----|
|`%DMY`|`##/##/####`|Date in the specified format.|
|`%MDY`|`##.##.####`|Date in the specified format.|
|`%YMD`|`####-##-##`|Date in the specified format.|
|`%H`|`#:##?##:##?#:##:##?##:##:##`|Time in specified formats.|

```html
<!-- Time shortcut -->
<input type="text" data-wd-mask="model{%H}" placeholder="Time" />

<!-- Date shortcut -->
<input type="text" data-wd-mask="model{%DMY}" placeholder="Date" />

<!-- Some 3-digit group code -->
<input type="text" data-wd-mask="model{###.###.###}" placeholder="Code" />

<!-- Adding error message -->
<input type="text" data-wd-mask="model{###.###.###}msg{Incorrect code!}" placeholder="Code*" />

<!-- With a check function -->
<script>
function myCheck(x) {
	/*-- Checking numbers in sequence --*/
	let check = /(00|11|22|33|44|55|66|77|88|99)/;
	return !check.test(x);
}
</script>

<input type="text" placeholder="Code**"
	data-wd-mask="model{###.###.###}msg{Incorrect code! Do not repeat numbers.}call{myCheck}"
/>
```
