# WD ATTR Edit Tool

The target of the attribute is the element that contains it and the result influences the referenced textual content.


The tool uses the `execCommand` method to do its work:

```html
document.execCommand(aCommandName, aShowDefaultUI, aValueArgument)
```

The attribute argument (`data-wd-edit`) is a reference to the _aCommandName_ argument and its value is a reference to the _aValueArgument_ argument of the _execCommand_ method. The value of _aShowDefaultUI_ is `false`.

The use of the tool is delicate as its obsolescence in browsers can occur at any time. See [Mozilla Page](https://developer.mozilla.org/en-US/docs/Web/API/document/execCommand) for get more details.

HTML elements that can receive the `contenteditable` attribute.

```html
<nav>
	<a href="#" data-wd-edit="bold{}" ><b>B</b></a>
	<a href="#" data-wd-edit="italic{}" ><i>I</i></a>
	<a href="#" data-wd-edit="underline{}" ><u>U</u></a>
	<a href="#" data-wd-edit="createLink{}" >Link</a>
</nav>

<div contentEditable="true">
<h3>Lorem Ipsum</h3>
<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nunc bibendum, turpis hendrerit euismod condimentum, augue urna fringilla elit, a facilisis est ante et ex. Nam cursus quam at arcu aliquet sodales. Aliquam bibendum quam elementum orci imperdiet euismod. Vestibulum aliquam tortor sem, ac sodales felis congue a. Donec vel pretium quam. Ut eleifend, ipsum id tristique pretium, velit leo convallis diam, vitae suscipit lacus justo eget felis. Suspendisse efficitur dui sed dapibus euismod.</p>
</div>
```
