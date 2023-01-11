# WD Attributes Tools

This library module consists of a set of HTML attributes that make the document dynamic and reduce the demand for commonly used scripts.

The tools of the module [WD JS DOM Tools](WD-JS-DOM-Tools) are represented by the attributes defined in this module and embedded directly in the body of the HTML elements.

To find the description of the tools presented in this section, it is recommended that you read the following topics:

- [Form](Form)
- [Glossary](Glossary)
- [JS DOM Tools](WD-JS-DOM-Tools)
- [Tools: DOM](Tools#dom)
- [Tools: HTML Attributes](Tools#html-attributes)
- [Types](Types)


## Attribute

To embed tools in the code, the generic `data` attribute is used. The attribute structure has the prefix `data-wd-` followed by the name of the tool, as shown below:

```html
<tag data-wd-tool="configuration"></tag>
```

|Name|Description|
|:---|:----------|
|[tool](#tools)|Defines the name of the tool.|
|[configuration](#configuration)|Defines the tool's configuration.|

## Configuration

The way to set the attribute depends on the specified tool, and can be in the following ways:

|Type|Description|
|:---|:----------|
|none|It has no defined value.|
|literal|The value is represented by its content literally.|
|indirect|The value is defined by a structure of type `name{value}`, where _name_ represents an argument and _value_ its value.|
|multiple|The value is defined by a sequence of indirect structures.|
|miscellaneous|The value consists of a sequence of settings, indirect or multiple, for the same tool, separated by the character `&`.|

The tool that accepts _miscellaneous_ configuration does not necessarily need to be configured as such, it depends on the need. The same can be said about the _multiple_ type tool.

```html
<!-- none type -->
<tag data-wd-tool="" ></tag>

<!-- literal type -->
<tag data-wd-tool="1" ></tag>

<!-- indirect type -->
<tag data-wd-tool="name{value}" ></tag>

<!-- multiple type -->
<tag data-wd-tool="name¹{value¹}name²{value²}..." ></tag>

<!-- miscellaneous type -->
<tag data-wd-tool="name¹{value¹}name²{value²}&name³{value³}..." ></tag>
```

There are two special arguments that generally indicate the target of the action to be performed by the tool defined in the attribute. The arguments are `$` and `$$`, which have the same working mechanism as the static methods of the same name (see [Query Selector](WD-JavaScript-Tools#query-selector)). Some tools support multiple targets (`$$`), others do not, and are not always necessary:

```html
<tag data-wd-tool="argument{value}${css selector}"></tag>
<tag data-wd-tool="argument{value}$${css selectors}"></tag>
```

Tools that require a target element to be specified, when not informed, **generally** assign the element where the attribute was informed as a target.

## Sensitivity

Each attribute is sensitive to one or more events and can affect the element itself that contains it or influence the behavior of other elements .

|Event|Description|
|:----|:----------|
|boot|Event linked to page loading (_onload_).|
|click|Event linked to a click action on the element (_onclick_).|
|data|Event linked to change in HTML attribute `data-wd-tool` through [method](WD-JS-DOM-Tools#data) or [attribute](WD-ATTR-Data-Tool) _data_.|
|input|Event linked to an action to change the value of form fields or editable fields (_oninput_).|
|load|Event linked to external data loading procedures (_XMLHttpRequest_).|
|focus|Event linked to an output of form fields (_onfocusout_).|
|size|Event linked to the resizing of the screen (_onresize_).|

Typing events have a delay to trigger.

## Features

Below is the list of available tools and their settings and sensitivities:

|[Tool](Tools)|[Configuration](#configuration)|[Sensitivity](#sensitivity)|
|:--:|:-----------------------------:|:-------------------------:|
|[data-wd-chart](WD-ATTR-Chart-Tool)|multiple|boot load data|
|[data-wd-click](WD-ATTR-Click-Tool)|none|boot load data|
|[data-wd-css](WD-ATTR-CSS-Tool)|miscellaneous|click|
|[data-wd-data](WD-ATTR-Data-Tool)|miscellaneous|click|
|[data-wd-device](WD-ATTR-Device-Tool)|multiple|boot load data size|
|[data-wd-edit](WD-ATTR-Edit-Tool)|multiple|click|
|[data-wd-filter](WD-ATTR-Filter-Tool)|miscellaneous|boot load data input|
|[data-wd-full](WD-ATTR-Full-Tool)|multiple|click|
|[data-wd-jump](WD-ATTR-Jump-Tool)|indirect|click|
|[data-wd-lang](WD-ATTR-Lang-Tool)|multiple|boot load data|
|[data-wd-load](WD-ATTR-Load-Tool)|multiple|boot load data|
|[data-wd-ask](WD-ATTR-Mask-Tool)|multiple|boot load data focus|
|[data-wd-nav](WD-ATTR-Nav-Tool)|miscellaneous|click|
|[data-wd-no-nubbles](WD-ATTR-NoBubbles-Tool)|none|click|
|[data-wd-output](WD-ATTR-Output-Tool)|multiple|boot load data input|
|[data-wd-page](WD-ATTR-Page-Tool)|multiple|boot load data|
|[data-wd-repeat](WD-ATTR-Repeat-Tool)|multiple|boot load data|
|[data-wd-send](WD-ATTR-Send-Tool)|miscellaneous|click|
|[data-wd-set](WD-ATTR-Set-Tool)|miscellaneous|click|
|[data-wd-shared](WD-ATTR-Shared-Tool)|literal|click|
|[data-wd-slide](WD-ATTR-Slide-Tool)|literal|boot load data|
|[data-wd-sort](WD-ATTR-Sort-Tool)|multiple|boot load data|
|[data-wd-tsort](WD-ATTR-Tsort-Tool)|none|click|
|[data-wd-url](WD-ATTR-URL-Tool)|literal|boot load data|
|[data-wd-vform](WD-ATTR-Vform-Column-Tool)|literal|focus|
