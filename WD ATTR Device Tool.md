# WD ATTR Device Tool

The reference for how the attribute works is in the following tools:

- [WD JS DOM Tools: css](WD-JS-DOM-Tools#css)

The target of the attribute is the element that contains it and the result influences its style through CSS styling (`class` attribute).

The attribute has the following arguments:

|Name|Type|Mandatory|Description|
|:--:|:--:|:-------:|:----------|
|desktop|String|No|CSS style to be used when dealing with desktop screens.|
|mobile|String|No|CSS style to use when dealing with mobile device screens (phone/tablet).|
|phone|String|No|CSS style to use when dealing with phone device screens.|
|tablet|String|No|CSS style to use when dealing with tablet screens.|

#### Screen definitions:

- desktop
	- For screen sizes starting at 768px.
	- Eliminates classes defined on mobile, tablet and phone.
- mobile
	- For screen sizes smaller than 768px.
	- Eliminates classes defined on desktop.
- tablet
	- For screen sizes from 600 to 767px.
	- Eliminates classes defined on desktop and phone.
- phone
	- For screen sizes smaller than 600px.
	- Eliminates classes defined on desktop and tablet.

```html
<tag
	data-wd-device="desktop{style1}mobile{style2}phone{style3}tablet{style4}" class="slyle5"
></tag>
```

In the example above, the `class` attribute will have the following values depending on the screen:

|Screen|Size (px)|class|
|:----:|:-------:|:---:|
|Desktop|`>= 768`|style1 **style5**|
|tablet|`>= 600 && < 768`|_style2_ style4 **style5**|
|phone|`< 600`|_style2_ style3 **style5**|








The purpose of the tribute is to make the element responsive by defining classes depending on screen size, without the need for specific CSS code.

## Linked Methods

- [class](WD-JS-DOM-Tools#class)

## Sensitivity

- [Attribute change](WD-Attributes-Tools#attribute-change)
- [Loading page](WD-Attributes-Tools#loading-page)
- [Loading procedures](WD-Attributes-Tools#loading-procedures)
- [Screen resizing](WD-Attributes-Tools#screen-resizing)

## Target

The element itself.

## Configuration

- [Multiple Actions](WD-Attributes-Tools#multiple-actions)

## Attribute

```html
<div data-wd-device="action¹{value¹}action²{value²}...">...</div>
```

`action`: Screen reference:

- desktop
	- For screen sizes starting at 768px.
	- Eliminates classes defined on mobile, tablet and phone.
- mobile
	- For screen sizes smaller than 768px.
	- Eliminates classes defined on desktop.
- tablet
	- For screen sizes from 600 to 767px.
	- Eliminates classes defined on desktop and phone.
- phone
	- For screen sizes smaller than 600px.
	- Eliminates classes defined on desktop and tablet.

`value`: Class names separated by space.
