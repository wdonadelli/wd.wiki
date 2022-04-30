# WD Attributes Tools

This library module consists of a set of HTML attributes that make the document dynamic and reduce the demand for commonly used scripts.

The tools of the module [WD JS DOM Tools](WD-JS-DOM-Tools) are represented by the attributes defined in this module and embedded directly in the body of the HTML elements.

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

## Tools

Below is the list of available tools and their settings and sensitivities:

|Tool|[Configuration](#configuration)|[Sensitivity](#sensitivity)|Description|
|:--:|:-----------------------------:|:-------------------------:|:----------|
|[chart](WD-ATTR-Chart-Tool)|multiple|boot load data|Graph plotting from a table or CSV file.|
|[click](WD-ATTR-Click-Tool)|none|boot load data|Triggers a click event.|
|[css](WD-ATTR-CSS-Tool)|miscellaneous|click|Handles the `class` attribute of the HTML element.|
|[data](WD-ATTR-Data-Tool)|miscellaneous|click|Handles the `data` attribute of the HTML element.|
|[device](WD-ATTR-Device-Tool)|multiple|boot load data size|Handles the `class` attribute of the HTML element according to the screen size.|
|[edit](WD-ATTR-Edit-Tool)|multiple|click|Handles the textual content of editable fields.|
|[filter](WD-ATTR-Filter-Tool)|miscellaneous|boot load data input|Creates a mechanism to filter elements that match the textual content.|
|[full](WD-ATTR-Full-Tool)|multiple|click|Displays the specified element in full screen.|
|[load](WD-ATTR-Load-Tool)|multiple|boot load data|Load external documents.|
|[mask](WD-ATTR-Mask-Tool)|multiple|boot load data focus|Defines a mask to apply to the element's content.|
|[nav](WD-ATTR-Nav-Tool)|miscellaneous|click|Defines navigation and display of elements.|
|[noBubbles](WD-ATTR-NoBubbles-Tool)|none|click|Secondary tool that prevents click events from spreading to parent elements.|
|[output](WD-ATTR-Output-Tool)|multiple|boot load data input|Defines, through a function, the value of the element by changing other fields.|
|[page](WD-ATTR-Page-Tool)|multiple|boot load data|Defines a set of child elements to display.|
|[repeat](WD-ATTR-Repeat-Tool)|multiple|boot load data|Creates child elements from a template and a CSV or JSON file.|
|[send](WD-ATTR-Send-Tool)|miscellaneous|click|Sends data through a request and performs a defined action.|
|[set](WD-ATTR-Set-Tool)|miscellaneous|click|Sets values of specified HTML attributes.|
|[shared](WD-ATTR-Shared-Tool)|literal|click|Sets link for sharing on other pages.|
|[slide](WD-ATTR-Slide-Tool)|literal|boot load data|Creates a carousel-like mechanism for HTML elements.|
|[sort](WD-ATTR-Sort-Tool)|multiple|boot load data|Orders elements by textual content.|
|[tsort](WD-ATTR-Tsort-Column-Tool)|none|click|Sort columns in a table.|
|[url](WD-ATTR-URL-Tool)|literal|boot load data|Retrieves URL information for element content.|
|[vform](WD-ATTR-Vform-Column-Tool)|literal|focus|Checks the validity of form fields.|
