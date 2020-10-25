# WD ATTR Set Tool

The purpose of the attribute is to define the textual content (`textContent`/`value`) of the element from the content of another specified element.

## Linked Methods

- [DOM](WD-JS-DOM-Tools)

## Sensitivity

- [Click event](WD-Attributes-Tools#click-event)

## Target

Element content.

## Configuration

- [Simple Action with Argument](WD-Attributes-Tools#simple-action-with-argument)

## Attribute

```html
<div data-wd-set="${css}"></div>
<button type="button" data-wd-set="${css}" value="" >SET</button>
```

`$`: CSS selector that defines the group of elements to be applied to the specified behavior. If multiple elements are defined, the content of the last element will prevail (see [The Action $](WD-Attributes-Tools#the-action-)).
