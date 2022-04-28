# WD ATTR Set Tool

The reference for how the attribute works is in the following tools:

- [WD JS DOM Tools: set](WD-JS-DOM-Tools#set)

The tool's target is the elements identified in it and, if not defined, it will be applied to the element that contains it.

The attribute arguments, in addition to the $$ or $CSS selectors that define the target element, represent the attribute/method name of the target element and their values refer to the value to be set for these characteristics.

The strings _null_, _true_ and _false_ will be transformed to `null`, `true` and `false`, respectively, when used as values to be defined.

```html
<ul id="list">
	<li>-</li>
	<li>-</li>
	<li>-</li>
</ul>

<h3>Change textual content and tooltips</h3>
<button type="button" data-wd-set="textContent{Bye}title{Bye Bey}$${#list > *}">Bye</button>
<button type="button" data-wd-set="textContent{Hi}title{Hi!!!}$${#list > *}">Hi</button>

<h3>Disable Element</h3>

<input type="text" value="ABCDEFGHI" id="input" />

<button type="button" data-wd-set="disabled{true}${#input}">True</button>
<button type="button" data-wd-set="disabled{false}${#input}">False</button>
<button type="button" data-wd-set="disabled{?}${#input}">Toggle</button>

<h3>Change the Value</h3>

<input type="text" id="family" disabled="" />

<a href="#family" data-wd-set="value{mom}${#family}">Mom</a>
<a href="#family" data-wd-set="value{dad}${#family}">Dad</a>
<a href="#family" data-wd-set="value{son}${#family}">Son</a>
<a href="#family" data-wd-set="value{daughter}${#family}">Daughter</a>
```
