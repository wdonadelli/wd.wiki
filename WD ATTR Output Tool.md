# WD ATTR Output Tool

The tool's target is the elements itself, whose value will be influenced by the elements identified in it.

The attribute has the following arguments:

|Name|Type|Mandatory|Description|
|:--:|:--:|:-------:|:----------|
|call|String|Yes|Name of the function that will set the value of the element.|
|$ or $$|CSS|Yes|Indicates the elements whose changes will influence the value of the field.|

The call function must be within the scope of `window` to be located.


```html
<script>
function myJoin() {
	let first = document.getElementById("first").value;
	let last  = document.getElementById("last").value;
	return last.toUpperCase()+", "+first.toLowerCase();
}
</script>

<div>
	<label>First Name</label>
	<input type="text" id="first" />
</div>

<div>
	<label>Last Name</label>
	<input type="text" id="last" />
</div>

<p data-wd-output="$${#first, #last}call{myJoin}"></p>
```
