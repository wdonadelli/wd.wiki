# WD CSS Form Style

Defines characteristics for form elements.

__Note__: The suffix `-child` does not applies.

## Block

- `wd-vform`: Sets the organization of form (child) elements vertically.
- `wd-hform`: Defines the organization of form elements (children) horizontally.

## Form Fields

- `wd-label`: Defines a label.
- `wd-input`: Defines a data entry field.
- `wd-button`: Defines a button.

__Note__: The types _radio_ and _checkbox_ must be within a _label_ element. In the color input type, the `wd-button` class should be used instead of `wd-input`.


## Messages

### Parent Element

- `wd-input-msg`: Defines the characteristics of a message box for the form element.

__Note__: The message container must be the __next sibling__ of the form element (`wd-input` or `wd-button`)

### Child Elements

- `wd-input-help`: Defines an auxiliary informational message for the data entry field.
- `wd-input-warn`: Defines an auxiliary alert message for the data entry field.

__Note__: Alert messages will be displayed when the form element (`wd-input`) contains an __invalid value and is in focus__. Help messages will be displayed when the form element (`wd-input` or `wd-button`) __is in focus__. The alert message overlaps the help message.

## [Examples](https://wdonadelli.github.io/wd/examples/wd_css_form_style.html)
