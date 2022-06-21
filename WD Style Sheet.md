# WD Style Sheet

_WD Style Sheet_ is a library written in CSS whose purpose is to provide basic style standards for web application development.

## Main Attribute

To enable the style provided by the library, an ancestor element must be considered with the value of the `wd` class. Otherwise, save elements styled through standardization, the browser's default style will be applied.

```html
<div>
	<div class="wd-example">The style will not be applied.</div>
</div>

<div class="wd">
	<div class="wd-example">The style will be applied.</div>
</div>
```

To enable the library tools for any element of the HTML document, you can insert the `wd` attribute in the `html` tag.

```html
<!DOCTYPE html>
<html class="wd">
...
```

## Structure of Attributes

Styles are defined in lowercase alphanumeric characters and dashes.

The name of style tools starts with the prefix `wd` followed by the name of the style, which identifies its behavior, separated by a dash:

```html
<div class="wd-name">content</div>
```

### Additional Parameters

Some attributes may contain parameters that modify their default behavior to give the tool a variety of styling options. The parameter is specified after the style name separated by a dash, and can be simple or compound:

```html
<div class="wd-name-parameter">Simple</div>

<div class="wd-name-parameter1-parameter2">Compound</div>
```

Below is a list of the main parameters found in the library:

|Parameter|Type|Description|
|:-------:|:--:|:----------|
|n|Position|North, top.|
|ne|Position|Northeast, top-right.|
|e|Position|East, right.|
|se|Position|Southeast, bottom-right.|
|s|Position|South, bottom.|
|sw|Position|South-west, bottom-left.|
|w|Position|West, left.|
|nw|Position|Northwest, top-left.|
|c|Position|Center, middle.|
|enter|Mouse|Triggered when inside the element.|
|leave|Mouse|Triggered when outside the element.|
|in|Mouse|Triggered when inside the parent element.|
|out|Mouse|Triggered when outside the parent element.|
|x|Intensity|Applies an extra value.|
|xx|Intensity|Applies a double extra value.|
|none|Heritage|Forces the effect to be disabled when inherited from the parent element.|

Other parameters try to speak for themselves when describing your specialty.

### Inheritances

Some styles accept the additional `child` parameter whose purpose is to transfer the effects of the style to the children of the containing element, without affecting the element holding the attribute. The suffix `child` must be added to the end of the attribute separated by a dash:

```html
<div class="wd-name-child wd-name-parameter-child">
	<div>The style effect will be displayed on this element</style>
	<div>The style effect will be displayed on this element</style>
	<div>The style effect will be displayed on this element</style>
</div>
```

The example above has the same effect as the example below for attributes that accept the suffix `child`:

```html
<div>
	<div class="wd-name wd-name-parameter">The style effect will be displayed on this element</style>
	<div class="wd-name wd-name-parameter">The style effect will be displayed on this element</style>
	<div class="wd-name wd-name-parameter">The style effect will be displayed on this element</style>
</div>
```

### Ancestor and Descendants

Some styles require your ancestor to be provided with some specific configuration to make the tool work. In such cases, both the parent container and the child elements will need class attributes to achieve the expected behavior.

```html
<div class="wd-parent-style">
	<div class="wd-child-style">Content</style>
</div>
```

### Styling Naturally

Some styles, normally specified in the ancestor element, are applied directly from the use of natural HTML elements, it is not necessary to specify class attributes in the child elements to achieve the defined behavior.

Therefore, when preparing the HTML document, it is important to use the elements (_tags_) for their intended purpose (preferred behavior) to achieve the expected result. For generic elements, use the _div_ (block) and _span_ (inline) tags.

```html
<div class="wd-example">
	<article>I will have a certain style.</article>
	<section>I will have different style.</section>
</div>
```

### Complementary Attributes

Some class attributes have complementary attributes to change the default behavior.

```html
<div class="wd-main wd-complementary"></div>
```

## Normalize

Few elements are normalized by the library. Therefore, if it is necessary to establish a strict standardization to increase compatibility between browsers, an appropriate library should be linked for this purpose.

## Base

Some elements are styled by the library using the `wd` class attribute.

These stylizations act on the appearance of the elements (colors, font, alignment), their dimensions (padding, margin), display (display, position) and effects (shadow, opacity, border).

Among the elements that receive such stylizations, we highlight the browser (_nav_), headers/footers (_h1-6_, _header_, _footer_), blocks of text (_p_, _pre_, _blockquote_), image (_figure_, _figcaption_, _img_), lists (_ul_, _ol_, _dl_), table (_table_) and form elements (_input_, _textarea_, _select_, _fieldset_, _button_).


