# WD CSS Base Style

The basic elements are stylized by applying the class value `wd` to an ancestral element, without the need to apply individual classes.

The following HTML elements undergo this process:

## article

The `article` container has padding and vertical margin, except for the first and last child, where the upper and lower margins will be null, respectively.

## footer

The `footer` container has padding and vertical margin, except for the last child, where the upper and lower margins will be null, respectively.

When a child of the [`article`](#article) container, the margin will adapt to the internal filling of the parent element, ignoring it and taking up all the space of the container up to the border.

Child elements of `footer` have a vertical margin, except when they are the first or last child and when dealing with the [`nav`](#nav) element.

## header

The `header` container has padding and vertical margin, except for the first child, where the upper and lower margins will be null, respectively.

When a child of the [`article`](#article) container, the margin will adapt to the internal filling of the parent element, ignoring it and taking up all the space of the container up to the border.

Child elements of `header` have a vertical margin, except when they are the first or last child and when dealing with the [`nav`](#nav) element.

## nav

The `nav` container is intended to group links, but other elements are accepted as well. The elements `a` and` span` will have a different format when they are clicked.

When a child of the [`header`](#header) or [`footer`](#footer) container, the margin will adapt to the internal filling of the parent element, ignoring it and taking up all the space of the container up to the edge. Likewise, the top and bottom margins will also adapt when the element is the first or last child, respectively, and this behavior is repeated when it is the child of [`article`](#article).

## Other Elements

The elements below will have custom formatting with the application of the `wd` class attribute.

- details (_left margin when child of element of the same type_)
- summary (_cursor and padding_)
- h1-h6 (_font_)
- p (_margin_)
- blockquote (_margin_)
- pre (_margin_)
- code (_font_)
- a (_color_)
- hr (_border_)
- figure (_margin_)
- picture (_margin_)
- img (_display, align_)
- figcaption (_font_)
- ol (_margin_)
- ul (_margin_)
- dl (_margin_)
- dt (_margin, font_)
- dd (_padding_)
- li (_padding, position_)
- table (_margin, align, border, font_)
- caption (_font, align, padding_)
- th (_padding, font, align_)
- td (_padding_)
- form (_margin_)
- fieldset (_margin, border_)
- legend (_padding_)
- input (_size, color, font, border_)
- select (_size, color, font, border_)
- textarea (_size, color, font, border_)
- button (_size, color, font, border_)

The description next to the elements is simplified.
