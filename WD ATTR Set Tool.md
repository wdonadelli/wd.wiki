# WD ATTR Set Tool

The purpose of the attribute is to define the textual content (`textContent`/`value`) of the element to another specified element.

## Linked Methods

- [DOM](WD-JS-DOM-Tools)

## Sensitivity

- [Click event](WD-Attributes-Tools#click-event)

## Target

Content of the elements defined in the attribute.

## Configuration

- [Multiple Configurations](WD-Attributes-Tools#multiple-configurations)

## Attribute

```html
<div data-wd-set="text{content}value{content}${css¹}&${css²}...">Content</div>
```

`text`: (Optional) Defines the textual content of the defined elements

`value`: (Optional) Defines the `value` attribute in the case of a form element.

`content`: Value of textual content or attribute, as appropriate.

`$`: CSS selector that defines the group of elements to be applied to the specified behavior. If undefined, it will be applied to the element itself (see [The Action $](WD-Attributes-Tools#the-action-)).
