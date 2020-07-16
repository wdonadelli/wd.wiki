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

__Note__: Elements with warning or help messages must be siblings of the input element, whose class attribute must contain the `wd-input` class, and must be positioned after the reference element.

### Child Elements

- `wd-input-help`: Defines an auxiliary informational message for the data entry field.
- `wd-input-warn`: Defines an auxiliary alert message for the data entry field.

__Note__: Alert messages will be displayed when the reference element contains an invalid value. Help messages will be displayed when the reference element has focus. Alert message is preferred over help message.

## [Examples](https://wdonadelli.github.io/wd/examples/wd_css_form_style.html)
