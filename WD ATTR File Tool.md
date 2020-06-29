# WD ATTR File Tool

The purpose of the attribute is to define restrictions prior to the file type input element.

If any restrictions are broken, a message will be displayed and the element will be cleared.

## Linked Methods

_No associated method._.

## Sensitivity

- [Value change](WD-Attributes-Tools#value-change)

## Target

The element itself.

## Configuration

- [Multiple Actions](WD-Attributes-Tools#multiple-actions)

## Attribute

```html
data-wd-send="size{value¹}type{value²}char{value³}char{value⁴}len{value⁵}total{value⁶}"
```

`size`: Sets the maximum file size individually (in Bytes).

`type`: Defines the allowed _MIME Types_ separated by space.

`char`: Defines the characters not allowed in the file name.

`len`: Sets the maximum number of files.

`total`: Defines the maximum total file size (in Bytes).

## [Examples](https://wdonadelli.github.io/wd/examples/wd_attr_file_tool.html)
