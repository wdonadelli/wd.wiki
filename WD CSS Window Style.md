# WD CSS Window Style

Define resources for creating dialog boxes.

__Note__: The suffix `-child` does not applies.

## Background

- `wd-modal`: Sets a background for displaying the dialog box, preventing the elements of the main window from being manipulated while the window is open.

__Note__: The element will open when it receives the class value `wd-open`. See [action method](WD-JS-DOM-Tools#action) and [action attribute](WD-ATTR-Action-Tool).


## Dialog Box

- `wd-window`: Defines a full-screen dialog (default).

__Note__: The element will open when it receives the class value `wd-open`. See [action method](WD-JS-DOM-Tools#action) and [action attribute](WD-ATTR-Action-Tool). When it is inserted in a container with the value `wd-modal`, who should receive the value `wd-open` is the parent container only.

### Dialog Box Features

- `wd-win-small`: Defines a small dialog.
- `wd-win-medium`: Defines a medium dialog.
- `wd-win-big`: Defines a large dialog.
- `wd-win-top`: Defines a top dialog box.
- `wd-win-right`: Defines a dialog box on the right.
- `wd-win-bottom`: Defines a lower dialog box.
- `wd-win-left`: Defines a dialog box on the left.
- `wd-win-note`: Defines a dialog box for notes.

__Note__: All of the above values ​​must be used in conjunction with the `wd-window` value.

## [Examples](https://wdonadelli.github.io/wd/examples/wd_css_window_style.html)
