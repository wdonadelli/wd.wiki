# WD ATTR URL Tool

The reference for how the attribute works is in the following tools:

- [WD JS Tools: url](WD-JavaScript-Tools#url)

The tool's target is the element that contains it.


```html
<!-- The element value will be the URL hostname: -->
<input type="text" data-wd-url="$" />

<!-- The textual content of the element will be the protocol of the URL: -->
<label data-wd-url=":" ></label>

<!-- The element value will be the data value specified in the URL -->
<input type="text" data-wd-url="username" />
```

If an incorrect value is informed, nothing will happen to the element's value or textual content.
