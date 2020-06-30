# WD ATTR Request Tool

The purpose of the attribute is to make a web request.

The use of the [WD ATTR Send Tool](WD-ATTR-Send-Tool) is recommended.

## Linked Methods

- [request](WD-JS-Text-Tools#request)

## Sensitivity

- [Click event](WD-Attributes-Tools#click-event)

## Target

The element itself.

## Configuration

- [Multiple Actions](WD-Attributes-Tools#multiple-actions)

## Attribute

```html
data-wd-request="action{path}method{function}"
```

`action`: Request method:

- get
- post

`path`: path/file for sending information.

`function`: (optional) Defines the function to be performed during the request. The function must be within the scope of the `window` object.

## [Examples](https://wdonadelli.github.io/wd/examples/wd_attr_request_tool.html)
