# WD ATTR Lang Tool

The reference for how the attribute works is in the following tools:

- [wd: lang](WD-JavaScript-Tools#wd-static-methods-and-properties)
- [WD JavaScript Tools: send](WD-JavaScript-Tools#send)

The attribute's destination is indifferent and can be applied to any element.

The attribute has the following arguments:

|Name|Type|Mandatory|Description|
|:--:|:--:|:-------:|:----------|
|path|String|Yes|Path of the JSON file containing the identifier and language structure.|
|method|String|No|Request method (POST/GET), see [send](WD-JavaScript-Tools#send).|
|$ or $$|CSS|No|Necessary if you want to use form field values to make the request.|

Using the arguments `$`or `$$` is not very useful during page load, it is more interesting in situations of dynamic attribute definition.

For dynamic assignments, see:

- [data](WD-JS-DOM-Tools#data)
- [data-wd-data](WD-ATTR-Data-Tool)

## JSON File Structure

The JSON file structure is composed of an object whose keys refer to the CSS selectors that identify the elements, except for the `*` selector. Each key of the main object is composed of objects whose keys indicate the language. The language will be obtained from the [lang](WD-JavaScript-Tools#wd-static-methods-and-properties) attribute library.

Language identifiers in the JSON file (second layer) must be **lowercase** and must have replaced dashes with underscores. Initially, the search for the complete language identifier will be performed. If not found, it will be searched for by its initials. Next, the identifier `*` will be searched, which will be used as a generic identifier (default), when its most faithful counterpart is not found. If it is not possible to identify the language information in the JSON file according to the rules above, the content will remain the one originally informed in the HTML.

For example, if the language identifier is `en-US`, initially the `en_us` key will be searched in the JSON file to define the content, then the `en` key and finally the `*` key


### JSON File

```json
{
	"#lang-id": {
		"*": "The identifier default (*) was chosen.",
		"pt": "Foi escolhida o identificador \"pt\".",
		"pt_br": "Foi escolhida o identificador \"pt-BR\".",
		"es": "Se eligió el identificador \"es\"."
	},
	".lang-css": {
		"*": "Default value used.",
		"pt": "Português (Brasil/Portugal)",
		"pt_br": "Português do Brasil",
		"es": "Español"
	},
	"label": {
		"pt_br": "Só existe em portugês do Brasil."
	}
}
```

## <s>JSON File Structure (No effect as of v4.2.2)</s>

<s>The structure of the JSON file is composed of an object whose keys refer to the identifiers of the elements. Each key of the main object is composed of objects whose keys indicate the language. The language will be obtained by the library from the [lang](WD-JavaScript-Tools#wd-static-methods-and-properties) attribute.</s>

<s>Language identifiers in the JSON file (second layer) must be **lowercase** and have replaced dashes with underscores. Initially, the search for the complete language identifier will be performed. If it is not found, it will be searched for by its initials. Afterwards, the `default` identifier will be searched, which will be used as a generic identifier. If it is not possible to identify the language information in the JSON file, blank content will be added to the element.</s>

<s>For example, if the language identifier is `en-US`, initially the key `en_us` will be searched in the JSON file to define the content, then the key `en` and finally the key `default`.</s>


### <s>JSON File (No effect as of v4.2.2)</s>


```json
{
	"id1": {
		"default": "The identifier \"default\" was chosen.",
		"pt": "Foi escolhida o identificador \"pt\".",
		"pt_br": "Foi escolhida o identificador \"pt-BR\".",
		"es": "Se eligió el identificador \"es\"."
	},
	"id2": {
		"default": "Default value used.",
		"pt": "Português (Brasil/Portugal)",
		"pt_br": "Português do Brasil",
		"es": "Español"
	},
	"id3": {
		"pt_br": "Só existe em portugês do Brasil."
	}
}
```

```html
<dl id="lang" data-wd-lang="path{myLang.json}">
	<dt>id1</dt>
	<dd id="id1"></dd>
	<dt>id2</dt>
	<dd id="id2"></dd>
	<dt>id3</dt>
	<dd id="id3"></dd>
</dl>
```


