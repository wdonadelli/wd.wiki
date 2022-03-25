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

|Type|Description|Examples|
|:---|:----------|:------:|
|Simple|The value is represented by its content as specified.||
|Argument|The content consists of the name of the argument followed by its value inserted between the characters `{}`.|`name{value}`|
|Arguments|The content consists of multiple arguments in sequence.|`arg¹{val¹}arg²{val²}...`|
|Multiple|The content consists of multiple settings separated by the `&` character.|`arg¹{val¹}&arg²{val²}...`|

There are two special arguments that generally indicate the target of the action to be performed by the tool defined in the attribute. The arguments are `$` and `$$`, which have the same working mechanism as the static methods of the same name (see [Query Selector](WD-JavaScript-Tools#query-selector)). They are not always necessary:

```html
<tag data-wd-tool="argument{value}${css selector}"></tag>
<tag data-wd-tool="argument{value}$${css selectors}"></tag>
```

## Sensitivity

Each attribute is sensitive to one or more events and can affect the element itself that contains it or influence the behavior of other elements .

|Event|Description|
|:----|:----------|
|Attribute change|Event linked to changing the attribute value using the [data](WD-JS-DOM-Tools#data) method.|
|Click event|Event linked to the click action on the element.|
|Input event|Event linked to the action of changing the value of forms.|
|Loading page|Event linked to page loading.|
|Loading procedures|Event linked to external data loading procedures.|
|Screen resizing|Event linked to the resizing of the screen.|
|Value change|Event linked to change of value in the form element.|

## Tools

Below is the list of available tools and their settings and sensitivities:

|Tool|Description|[Configuration](#configuration)|[Sensitivity](#sensitivity)|
|:--:|:----------|:-----------------------------:|:-------------------------:|
|[action](WD-ATTR-Action-Tool)||||
|[click](WD-ATTR-Click-Tool)||||
|[config](WD-ATTR-Config-Tool)||||
|[data](WD-ATTR-Data-Tool)||||
|[device](WD-ATTR-Device-Tool)||||
|[edit](WD-ATTR-Edit-Tool)||||
|[file](WD-ATTR-File-Tool)||||
|[filter](WD-ATTR-Filter-Tool)||||
|[load](WD-ATTR-Load-Tool)||||
|[mask](WD-ATTR-Mask-Tool)||||
|[page](WD-ATTR-Page-Tool)||||
|[repeat](WD-ATTR-Repeat-Tool)||||
|[send](WD-ATTR-Send-Tool)||||
|[sort](WD-ATTR-Sort-Tool)||||
|[sort Column](WD-ATTR-Sort-Column-Tool)||||

