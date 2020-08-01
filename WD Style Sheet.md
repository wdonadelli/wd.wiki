# WD Style Sheet

The __WD Style Sheet__ consists of a library written in CSS whose purpose is to provide the styling of the developing application by means of basic class attributes.

The tool relates **slightly** to the javascript tools resulting in integration between the two libraries.

For the style to be enabled, an ancestor must contain the value of class `wd`. In case it does not have it, standard default or the one defined in the stylization for normalization will be applied. To apply the effects of the style to every HTML document, just insert it in the `html` tag.

## Attributes

The class attribute starts with the prefix `wd-` followed by the style name:

```
wd-styleName
```

Some styles have the suffix `-child` aimed at applying the characteristics of the style to the children of the element indicated with the class:

```
wd-styleName-child
```

## Categories

The attributes that define the CSS classes have been divided into the following characteristics:

- [WD CSS Normalize](WD-CSS-Normalize)
- [WD CSS Base](WD-CSS-Base)
- [WD CSS Components](WD-CSS-Components)
- [WD CSS Utilities](WD-CSS-Utilities)
