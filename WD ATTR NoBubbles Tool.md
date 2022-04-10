# WD ATTR No Bubbles Tool

The target of the attribute is the containing element itself and its parent elements.


The purpose of the tool is to stop the expansion of the click event of the other tools that work in the same way.

```html
<style>
.red {background-color: #FF0000;}
.green {background-color: #00FF00;}
</style>

<h4>Click on the buttons to set the green color.</h4>

<div data-wd-css="${#core}&${#core}add{red}" style="border: 1px solid black; text-align: center;" >

	<div id="core" style="border: 1px solid black; margin: 20px; padding: 20px;" >

		<!-- When clicking on the button, the event will expand to its superior elements. -->
		<button type="button"
			data-wd-css="${#core}&${#core}add{green}"
		>It won't work</button>

		<!-- By clicking the button, the event will be restricted to its element. -->
		<button type="button"
			data-wd-css="${#core}&${#core}add{green}"
			data-wd-no-bubbles=""
		>It will work</button>

	</div>

</div>
```
