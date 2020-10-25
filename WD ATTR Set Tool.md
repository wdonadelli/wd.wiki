# WD ATTR Set Tool

The purpose of the attribute is to define the textual content (`textContent`/`value`) of the element to another specified element.

## Linked Methods

- [DOM](WD-JS-DOM-Tools)

## Sensitivity

- [Click event](WD-Attributes-Tools#click-event)

## Target

Content of the elements defined in the attribute.

## Configuration

- [Simple Action with Argument](WD-Attributes-Tools#simple-action-with-argument)

## Attribute

```html
<div data-wd-set="${css}">Content</div>
<button type="button" data-wd-set="${css}" value="Content" >SET</button>
```

`$`: CSS selector that defines the group of elements to be applied to the specified behavior. (see [The Action $](WD-Attributes-Tools#the-action-)).
