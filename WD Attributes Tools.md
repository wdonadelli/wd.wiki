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
|literal|The value is represented by its content as specified.|
|indirect|The content consists of the name of the argument followed by its value inserted between the characters `{}`.|
|multiple|The content consists of multiple arguments in sequence.|
|miscellaneous|The content consists of multiple settings separated by the `&` character.|

```html
<!-- literal type -->
<tag data-wd-tool="" ></tag>
<tag data-wd-tool="1" ></tag>

<!-- indirect type -->
<tag data-wd-tool="name{value}" ></tag>

<!-- multiple type -->
<tag data-wd-tool="name¹{value¹}name²{value²}..." ></tag>

<!-- miscellaneous type -->
<tag data-wd-tool="name¹{value¹}name²{value²}&name³{value³}..." ></tag>
'''

There are two special arguments that generally indicate the target of the action to be performed by the tool defined in the attribute. The arguments are `$` and `$$`, which have the same working mechanism as the static methods of the same name (see [Query Selector](WD-JavaScript-Tools#query-selector)). They are not always necessary:

```html
<tag data-wd-tool="argument{value}${css selector}"></tag>
<tag data-wd-tool="argument{value}$${css selectors}"></tag>
```

## Sensitivity

Each attribute is sensitive to one or more events and can affect the element itself that contains it or influence the behavior of other elements .

|Event|Description|
|:----|:----------|
|boot|Event linked to page loading.|
|click|Event linked to a click action on the element.|
|input|Event linked to an action to change the value of form fields or editable fields.|
|load|Event linked to external data loading procedures (unrelated to boot).|
|out|Event linked to an output of form fields.|
|resize|Event linked to the resizing of the screen.|
|set|Event linked to a change or definition of the "data" attribute using the appropriate library method for this purpose (see [data](WD-JS-DOM-Tools#data))|

## Tools

Below is the list of available tools and their settings and sensitivities:

|Tool|[Configuration](#configuration)|[Sensitivity](#sensitivity)|Description|
|:--:|:-----------------------------:|:-------------------------:|:----------|
|[chart](WD-ATTR-Chart-Tool)|multiple|load set|Graph plotting from a table or CSV file.|
|[click](WD-ATTR-Click-Tool)|literal|load set|Triggers a click event.|
|[css](WD-ATTR-Css-Tool)|miscellaneous|click|Handles the `class` attribute of the HTML element.|
|[data](WD-ATTR-Data-Tool)|miscellaneous|click|Handles the `data` attribute of the HTML element.|
|[device](WD-ATTR-Device-Tool)|multiple|load set resize|Handles the "class" attribute of the HTML element according to the screen size.|
|[edit](WD-ATTR-Edit-Tool)|multiple|click|Handles the textual content of editable fields.|
|[filter](WD-ATTR-Filter-Tool)|miscellaneous|load set input|Creates a mechanism to filter elements that match the textual content.|
|[full](WD-ATTR-Load-Tool)|multiple|click|Displays the specified element in full screen.|
|[load](WD-ATTR-Load-Tool)|multiple|boot load set|Load external documents.|
|[mask](WD-ATTR-Mask-Tool)|multiple|load set out||


|[page](WD-ATTR-Page-Tool)||||
|[repeat](WD-ATTR-Repeat-Tool)||||
|[send](WD-ATTR-Send-Tool)||||
|[sort](WD-ATTR-Sort-Tool)||||
|[sort Column](WD-ATTR-Sort-Column-Tool)||||

