# WD ATTR Send Tool

The reference for how the attribute works is in the following tools:

- [WD JS Tools: send](WD-JavaScript-Tools#send)
- [WD JS DOM Tools: vform](WD-JS-DOM-Tools#vform)
- [WD JS DOM Tools: form](WD-JS-DOM-Tools#form)

The tool's target is the element that contains it. The tool makes web requests and can send form data. The elements specified in the tool, if any, must be form fields whose values are intended to be sent in the request.

The attribute has the following arguments:

|Name|Type|Mandatory|Description|
|:--:|:--:|:-------:|:----------|
|path|String|Yes|See [action](WD-JavaScript-Tools#send) argument.|
|method|String|No|See [method](WD-JavaScript-Tools#send) argument.|
|call|String|No|See [callback](WD-JavaScript-Tools#send) argument.|
|$ or $$|CSS|No|Defines the form fields containing the data to be submitted.|

The `call` function must be within the scope of `window` to be located.

path{file}method{get|post}${form}call{name}

```html
<!-- Simple request -->
<button type="button"
	data-wd-send="path{myFile.php?id=123}method{GET}"
>Submit</button>

<!-- Request with form data submission -->
<form id="myForm1">
	<input type="text" name="name" required="" placeholder="Name" />
	<input type="number" name="age" placeholder="Age" />
</form>

<button type="button"
	data-wd-send="path{myFile.php}$${#myForm1 > input}"
>Submit</button>

<!-- Request with return handling -->
<script>
function myCheck(x) {
	if (!x.closed) return;
	if (x.status === "ERROR")
		return wd("Something went wrong.").signal("Error");
	if (x.status === "DONE")
		return wd("Request returned successfully!").signal("Success");
	return wd("status: "+x.status).signal("Undefined")
}
</script>

<form id="myForm2">
	<input type="text" name="name" required="" required="" placeholder="Name" />
	<input type="number" name="age" required="" placeholder="Age" />
</form>

<button type="button"
	data-wd-send="path{myFile.php}$${#myForm2 > input}call{myCheck}"
>Submit</button>
```














```html
<button type="button" data-wd-send="action{path}${css}callback{function}">Send</button>
```

`action`: Request method:

- get
- post

`path`: path/file for sending information.


`css`: (optional) CSS selector that defines the form elements for obtaining information (see [The Action $](WD-Attributes-Tools#the-action-)).

`function`: (optional) Defines the function to be performed during the request. The function must be within the scope of the `window` object.
