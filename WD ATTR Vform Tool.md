# WD ATTR Vform Tool

The reference for how the attribute works is in the following tools:

- [WD JS Tools: send](WD-JavaScript-Tools#send)

The attribute's destination is the element itself (form) that contains it and the result influences its validity in requests.







For example, to define the attribute `data-wd-slide` with the value equal to `1000`, proceed as follows:

```html
<tag data-wd-data="wdSlide{1000}"></tag>
<!-- or -->
<tag data-wd-data="wd-slide{1000}"></tag>
```

To remove the attribute, just set the value to _null_ (`data-wd-data="wdSlide{null}"`).

This attribute has **important** use in the dynamic definition of other tools in the library.

For example, to create a dynamic list orderer using buttons, proceed as follows:

```html
<ul id="list" >
	<li>Item 3</li>
	<li>Item 1</li>
	<li>Item 5</li>
	<li>Item 4</li>
	<li>Item 2</li>
</ul>

<!-- Sort ascending (data-wd-sort="order{1}"): -->
<button type="button" data-wd-data="wdSort{order{1}}${#list}">Ascending</button>

<!-- Sort descending (data-wd-sort="order{-1}"): -->
<button type="button" data-wd-data="wdSort{order{-1}}${#list}">Descending</button>
```



















The purpose of the attribute is to define restrictions prior to the file type input element.

If any restrictions are broken, a message will be displayed and the element will be cleared.

## Linked Methods

- [message](WD-JS-Text-Tools#message)

## Sensitivity

- [Value change](WD-Attributes-Tools#value-change)

## Target

The element itself. The attribute must be inserted inside the input tag of type file.

## Configuration

- [Multiple Actions](WD-Attributes-Tools#multiple-actions)

## Attribute

```html
<input type="file" data-wd-file="size{value¹}type{value²}char{value³}len{value⁴}total{value⁵}" multiple="" />
```

`size`: Sets the maximum file size individually (in Bytes).

`type`: Defines the allowed _MIME Types_ separated by space.

`char`: Defines the characters not allowed in the file name.

`len`: Sets the maximum number of files.

`total`: Defines the maximum total file size (in Bytes).

**Note**: All settings are optional.
