# WD ATTR Device Tool

The reference for how the attribute works is in the following tools:

- [WD JS DOM Tools: css](WD-JS-DOM-Tools#css)
- [WD JS Tools: device](WD-JavaScript-Tools#static-attributes)

The target of the attribute is the element that contains it and the result influences its style through CSS styling (`class` attribute).

The attribute has the following arguments:

|Name|Type|Mandatory|Description|
|:--:|:--:|:-------:|:----------|
|desktop|String|No|CSS style to be used when dealing with desktop screens.|
|mobile|String|No|CSS style to use when dealing with mobile device screens (phone/tablet).|
|phone|String|No|CSS style to use when dealing with phone device screens.|
|tablet|String|No|CSS style to use when dealing with tablet screens.|

#### Screen definitions:

See the [device](WD-JavaScript-Tools#static-attributes) attribute to understand the binding of device to screen size.

Regarding the types of device and their prevalence, see the table below:

|Device|Description|
|:----:|:----------|
|desktop|Eliminates classes defined on mobile, tablet and phone.|
|tablet|Eliminates classes defined on desktop and phone.|
|phone|Eliminates classes defined on desktop and tablet.|
|mobile|Encompasses _phone_ and _tablet_ devices and eliminates classes defined on _desktop_.|

```html
<tag
	data-wd-device="desktop{style0 style1}mobile{style2}phone{style3}tablet{style4}" class="slyle5"
></tag>
```

In the example above, the `class` attribute will have the following values depending on the screen:

|Screen|class|
|:----:|:---:|
|desktop|style0 style1 **style5**|
|tablet|_style2_ style4 **style5**|
|phone|_style2_ style3 **style5**|

