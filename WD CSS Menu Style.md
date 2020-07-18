# WD CSS Menu Style

Defines characteristics for the elaboration of navigation menus and secondary boxes (hidden by default) that can be used for options boxes or tooltip boxes (Procedures for hovering and clicking).

__Note__: The suffix `-child` does not applies.

## Navigator

- `wd-nav`: Defines a horizontal link grouper.
- `wd-vertical`: Defines a vertical link grouper.

__Note__: The `wd-vertical` value must be used in conjunction with `wd-nav`.

__Note__: When used in conjunction with the __Web Development__ tool, the children of `wd-nav` will have special behavior when they are clicked if the `a` and `span` tags are used.

## Secundary Boxes

### Parent Element

- `wd-tip`: Defines the parent element of the secondary box.

__Note__: Care with the effects of placing a block element inside another.

### Hover Child Element

__Note__: The box will open when the mouse is over it.

- `wd-tip-hover-top`: Defines an upper secondary box.
- `wd-tip-hover-right`: Defines a secondary box on the right.
- `wd-tip-hover-bottom`: Defines an lower secondary box.
- `wd-tip-hover-left`: Defines a secondary box on the left.

### Click Child Element

__Note__: The box will open when it receives the class value `wd-open`. See [action method](WD-JS-DOM-Tools#action) and [action attribute](WD-ATTR-Action-Tool).

- `wd-tip-click-top`: Defines an upper secondary box.
- `wd-tip-click-right`: Defines a secondary box on the right.
- `wd-tip-click-bottom`: Defines an lower secondary box.
- `wd-tip-click-left`: Defines a secondary box on the left.

## [Examples](https://wdonadelli.github.io/wd/examples/wd_css_menu_style.html)
