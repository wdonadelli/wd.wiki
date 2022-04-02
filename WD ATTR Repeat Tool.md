# WD ATTR Repeat Tool

The reference for how the attribute works is in the following tools:

- [WD JS DOM Tools: repeat](WD-JS-DOM-Tools#repeat)
- [WD JavaScript Tools: send](WD-JavaScript-Tools#send)
- [WD JS Text Tools: csv](WD-JS-Text-Tools#attributes)
- [WD JS Text Tools: json](WD-JS-Text-Tools#attributes)

The target of the attribute is the containing element itself, and the result influences its content.

The attribute has the following arguments:

|Name|Type|Mandatory|Description|
|:--:|:--:|:-------:|:----------|
|path|String|Yes|Path of the JSON or CSV file to use, in that order of prevalence, to clone child elements.|
|method|String|No|Request method (POST/GET), see [send](WD-JavaScript-Tools#send).|
|$ or $$|CSS|No|Necessary if you want to use form field values to make the request.|

Using the arguments `$`or `$$` is not very useful during page load, it is more interesting in situations of dynamic attribute definition.

For dynamic assignments, see:

- [data](WD-JS-DOM-Tools#data)
- [data-wd-data](WD-ATTR-Data-Tool)

#### Example JSON File

```json
[
	{"name": "Name1", "age": 10},
	{"name": "Name2", "age": 20},
	{"name": "Name3", "age": 30}
]
```

#### Example CSV File

```csv
name	age
Name1	10
Name2	20
Name3	30
```

##### HTML File

```html
<!-- Cloning with JSON file -->
<ul data-wd-repeat="path{myFile.json}" >
	<li>{{name}}, {{age}} years old.</li>
</ul>

<!-- Cloning with CSV file -->
<ul data-wd-repeat="path{myFile.csv}" >
	<li>{{name}}, {{age}} years old.</li>
</ul>

<!-- Loading data with sending information (must return a CSV or JSON structure) -->
<ul data-wd-repeat="path{myFile.php?id=1234}method{get}" >
	<li>{{name}}, {{age}} years old.</li>
</ul>

<!-- Loading data with form data (must return a CSV or JSON structure) -->
<form id="myForm">
	<input type="number" name="id" value="124" />
</form>

<ul data-wd-repeat="path{myFile.php}method{post}$${#myForm > input}" >
	<li>{{name}}, {{age}} years old.</li>
</ul>
```
