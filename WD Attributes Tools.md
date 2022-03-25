# WD Attributes Tools

This library module consists of a set of HTML attributes that make the document dynamic and reduce the demand for commonly used scripts.

The tools of the module [WD JS DOM Tools](WD-JS-DOM-Tools) are represented by the attributes defined in this module and embedded directly in the body of the HTML elements.

## Attribute

To embed tools in the code, the generic `data` attribute is used. The attribute structure has the prefix `data-wd-` followed by the name of the tool, as shown below:

```html
<tag data-wd-tool="configuration"></tag>
```

|Name|Description|
|:--:|:----------|
|[tool](#tools)|Defines the name of the tool.|
|[configuration](#configuration)|Defines the tool's configuration.|

## Configuration

The way to set the attribute depends on the specified tool, and can be in the following ways:

|Type|Description|Examples|
|:---|:----------|:------:|
|Simple|The value is represented by its content as specified.||
|Argument|The content is defined by the argument name (`arg`) and its value (`val`). The value, if necessary, will be informed between the characters `{}`, which must be inserted right after the name of the argument.|`arg{val}`|
|Arguments|The content consists of multiple arguments in sequence.|`arg¹{val¹}arg²{val²}...`|
|Multiple|The content consists of multiple settings separated by the `&` character.|`arg¹{val¹}&arg²{val²}...`|



### Simple Action

Occurs when the attribute's value needs to specify an action whose indication is defined by its name followed by the characters `{}`. For example:

```html
<div data-wd-tool="action{}"></div>
```
### Simple Action with Argument

It occurs when the action may require additional information, similar to a function argument. If necessary, information should be inserted between the characters `{value}`. For example:

```html
<div data-wd-tool="action{value}"></div>
```

### Multiple Actions

Occurs when the attribute's value can specify more than one action. For example:

```html
<div data-wd-tool="action¹{value¹}action²{value²}..."></div>
```

### Multiple Configurations

Occurs when the attribute value can contain multiple groups of actions. The groups of actions must be separated by the **&** character. For example:

```html
<div data-wd-tool="action¹{value¹}action²{value²}&action¹{value³}action²{value⁴}..."></div>
```












### The Action $

Some attributes require that a specific group of elements be specified, the targets of the action. This type of information is defined by the action `${}` whose value must be in the form of CSS selectors. For example:

```html
<div data-wd-tool="action{value}${css selectors}"></div>
```

## Sensitivity


Each attribute is sensitive to one or more events and can affect the element itself that contains it or influence the behavior of other elements .




The tools are executed when certain events occur, as shown below.

### Attribute change

Event linked to changing the attribute value using the [data](WD-JS-DOM-Tools#data) method.

### Click event

Event linked to the click action on the element.

### Input event

Event linked to the action of changing the value of forms.

### Loading page

Event linked to page loading.

### Loading procedures

Event linked to external data loading procedures.

### Screen resizing

Event linked to the resizing of the screen.

### Typing action

Event linked to the action of typing in forms.

### Value change

Event linked to change of value in the form element.






















The following attributes are defined:

- [WD ATTR Action Tool](WD-ATTR-Action-Tool)
- [WD ATTR Click Tool](WD-ATTR-Click-Tool)
- [WD ATTR Config Tool](WD-ATTR-Config-Tool)
- [WD ATTR Data Tool](WD-ATTR-Data-Tool)
- [WD ATTR Device Tool](WD-ATTR-Device-Tool)
- [WD ATTR Edit Tool](WD-ATTR-Edit-Tool)
- [WD ATTR File Tool](WD-ATTR-File-Tool)
- [WD ATTR Filter Tool](WD-ATTR-Filter-Tool)
- [WD ATTR Load Tool](WD-ATTR-Load-Tool)
- [WD ATTR Mask Tool](WD-ATTR-Mask-Tool)
- [WD ATTR Page Tool](WD-ATTR-Page-Tool)
- [WD ATTR Repeat Tool](WD-ATTR-Repeat-Tool)
- [WD ATTR Send Tool](WD-ATTR-Send-Tool)
- [WD ATTR Sort Tool](WD-ATTR-Sort-Tool)
- [WD ATTR Sort Column Tool](WD-ATTR-Sort-Column-Tool)

