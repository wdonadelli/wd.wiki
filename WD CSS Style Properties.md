# WD CSS Properties

You are advised to refer to sections [WD Style Sheet](WD-Style-Sheet) and [Tools](Tools) for concepts and style descriptions. Only supplementary information and examples will be dealt with in this area.

The styles follow the same rules of browser inheritance, except when there is a specific tool that counteracts such behavior.

Styles generally apply to the element itself, except for the [child](WD-Style-Sheet#inheritances). Dependent or complementary style cases will be specified.

## align

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-align-bottom|Yes||
|wd-align-center|Yes||
|wd-align-justify|Yes||
|wd-align-left|Yes||
|wd-align-middle|Yes||
|wd-align-right|Yes||
|wd-align-top|Yes||

```html
<p class="wd-align-justify">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras quis quam at magna malesuada viverra sit amet vel arcu. Donec tincidunt arcu porta elit ultrices.</p>
```

## b

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-b|Yes||
|wd-b-none|No||

```html
<p class="wd-b">Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
```

## bg

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-bg-base|Yes|Basic black and white.|
|wd-bg-black|Yes||
|wd-bg-blue|Yes||
|wd-bg-brown|Yes||
|wd-bg-green|Yes||
|wd-bg-grey|Yes||
|wd-bg-orange|Yes||
|wd-bg-pink|Yes||
|wd-bg-purple|Yes||
|wd-bg-red|Yes||
|wd-bg-white|Yes||
|wd-bg-yellow|Yes||

The header element has different styling.

```html
	<header class="wd-bg-blue">Lorem Ipsum</header>

	<p class="wd-bg-blue">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras quis quam at magna malesuada viverra sit amet vel arcu. Donec tincidunt arcu porta elit ultrices.</p>

	<section class="wd-bg-green">
		<header>Lorem Ipsum</header>
		<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras quis quam at magna malesuada viverra sit amet vel arcu. Donec tincidunt arcu porta elit ultrices.</p>
	</section>
```

## block

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-block|Yes||

```html
<div class="wd-block-child">
	<span>in line to block #1</span>
	<span>in line to block #2</span>
	<span>in line to block #3</span>
</div>

<input type="text" />
<input type="text" />
<input type="text" class="wd-block" />
<input type="text" />
<input type="text" />
```

## border

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-border|Yes||
|wd-border-e|Yes||
|wd-border-h|Yes||
|wd-border-n|Yes||
|wd-border-none|No||
|wd-border-s|Yes||
|wd-border-unseen|Yes|Applies a transparent border.|
|wd-border-v|Yes||
|wd-border-w|Yes||
|wd-border-x|Yes||
|wd-border-x-e|Yes||
|wd-border-x-h|Yes||
|wd-border-x-n|Yes||
|wd-border-x-s|Yes||
|wd-border-x-v|Yes||
|wd-border-x-w|Yes||
|wd-border-xx|Yes||
|wd-border-xx-e|Yes||
|wd-border-xx-h|Yes||
|wd-border-xx-n|Yes||
|wd-border-xx-s|Yes||
|wd-border-xx-v|Yes||
|wd-border-xx-w|Yes||

```html
<div class="wd-margin-x-child wd-bg-grey-child wd-align-center">
	<div class="wd-border">Style</div>
	<div class="wd-border-x">Style-X</div>
	<div class="wd-border-xx">Style-XX</div>

	<div class="wd-border-x-s">Style-S</div>
	<div class="wd-border-x-v">Style-V</div>
	<div class="wd-border-x-n">Style-N</div>

	<div class="wd-border-x-e">Style-E</div>
	<div class="wd-border-x-h">Style-H</div>
	<div class="wd-border-x-w">Style-W</div>
</div>
```

## box

|Attribute|Child|Obs|
|:-------:|:---:|:-:|
|wd-box|Yes|Small square box.|
|wd-box-x|Yes|Medium square box.|
|wd-box-xx|Yes|Large square box.|
|wd-box-h|Yes|Small horizontal rectangular box.|
|wd-box-h-x|Yes|Medium horizontal rectangular box.|
|wd-box-h-xx|Yes|Large horizontal rectangular box.|
|wd-box-v|Yes|Small vertical rectangular box.|
|wd-box-v-x|Yes|Medium vertical rectangular box.|
|wd-box-v-xx|Yes|Large vertical rectangular box.|

```html
<div class="wd-box-xx wd-bg-white">
	<div class="wd-box-x wd-bg-blue">
		<div class="wd-box wd-bg-green">
			<span>wd-box</span>
		</div>
		<span>wd-box-x</span>
	</div>
	<span>wd-box-xx</span>
</div>

<div class="wd-box-h-xx wd-bg-white">
	<div class="wd-box-h-x wd-bg-blue">
		<div class="wd-box-h wd-bg-green">
			<span>wd-box-h</span>
		</div>
		<span>wd-box-h-x</span>
	</div>
	<span>wd-box-h-xx</span>
</div>

<div class="wd-box-v-xx wd-bg-white">
	<div class="wd-box-v-x wd-bg-blue">
		<div class="wd-box-v wd-bg-green">
			<span>wd-box-v</span>
		</div>
		<span>wd-box-v-x</span>
	</div>
	<span>wd-box-v-xx</span>
</div>
```

## case

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-case-caps|Yes||
|wd-case-lower|Yes||
|wd-case-none|No||
|wd-case-title|Yes||
|wd-case-upper|Yes||


```html
<p class="wd-case-title">lorem ipSum</p>
<p class="wd-case-caps">Lorem Ipsum</p>
<p class="wd-case-upper">lorem ipsum</p>
```

## cloud

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-cloud|Yes||
|wd-cloud-enter|Yes|Applies the style on mouse input.|
|wd-cloud-in|No|Applies the style on mouseover to the parent container.|
|wd-cloud-leave|Yes|Applies the style on mouse-out.|
|wd-cloud-none|No||
|wd-cloud-out|No|Applies the mouse-over style to the parent container.|


```html
<div class="wd-margin-xx-child wd-border-child wd-align-center">
	<div class="wd-cloud">Main</div>
	<div class="wd-cloud-enter">Enter</div>
	<div class="wd-cloud-leave">Leave</div>
	<div style="position: relative; height: 100px;" class="wd-border-child wd-padd-child">
		<div class="wd-cloud-in wd-place-w">IN</div>
		<div class="wd-cloud-out wd-place-e">OUT</div>
	</div>
</div>
```

## code

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-code|No||

The styling inside the container that receives the attribute is represented by the following HTML elements:

|Element|Description|
|:-----:|:----------|
|code|Defines a style for html elements including opening and closing tags.|
|div|Defines the line of code and numbers it.|
|em|Sets the attribute name.|
|kbd|Defines a style for character (single quotes).|
|mark|Defines a style for keywords.|
|q|Defines a style for strings.|
|s|Defines a style for comments.|
|samp|Defines a style for outputs.|
|section|Defines a style for tabbed scopes.|
|var|Defines a style for values.|

```html
<div class="wd-code">
	<div><code>code</code></div>
	<div><kbd>kbd</kbd></div>
	<div><mark>mark</mark></div>
	<div><q>q</q></div>
	<div><samp>samp</samp></div>
	<div><s>s</s></div>
	<div><var>var</var></div>
	<section>
		<div>...</div>
		<section>
			<div>...</div>
		</section>
		<div>...</div>
	</section>
	<div><q>quotes <q>inside</q> quotes</q></div>
	<div><kbd>single (<kbd>inside</kbd>) quotes</kbd></div>
</div>
```
### JS Example

```html
<div class="wd-code">
	<div><s>//JavaScript function to calculate twice the value:</s></div>
	<div><mark>function</mark> double(value) {</div>
	<section>
		<div><mark>var</mark> x = <var>2</var> * value;</div>
		<div>console.log(</div>
		<section>
			<div><q>The double of </q> + value + <q> is </q> + x + <q>.</q></div>
		</section>
		<div>);</div>
		<div><mark>return</mark> x;</div>
	</section>
	<div>}</div>
	<div>double(<var>5</var>);</div>
  <section>
    <samp>Returns 10</samp>
  </section>
  <div>double(<var>-10</var>);</div>
  <section>
    <samp>Returns -20</samp>
  </section>
</div>
```

### HTML Example

```html
<div class="wd-code">
	<div><s><code>!-- HTML Link and Table --</code></s></div>
	<div class="wd-code-line"><code>a href=<q>http://www.something.com</q></code>My Link<code>/a</code></div>
	<div></div>
	<div><code>table border=<q>1</q></code></div>
	<section>
		<div><code>tbody</code></div>
		<section>
			<div><code>tr</code></div>
			<section>
				<div><code>td</code>#1<code>/td</code></div>
				<div><code>td</code>#2<code>/td</code></div>
				<div><code>td</code>#3<code>/td</code></div>
			</section>
			<div><code>/tr</code></div>
		</section>
		<div><code>/tbody</code></div>
	</section>
	<div><code>/table</code></div>
</div>
```

## col

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-col|No|Applies to the parent container.|
|wd-col-01|No||
|wd-col-02|No||
|wd-col-03|No||
|wd-col-04|No||
|wd-col-05|No||
|wd-col-06|No||
|wd-col-07|No||
|wd-col-08|No||
|wd-col-09|No||
|wd-col-10|No||
|wd-col-11|No||
|wd-col-12|No||

The `wd-col` attribute must be applied to the parent container while the others must be applied to the child elements and will define the column sizes.

The parent container is divided into twelve parts, the number present as a parameter in the other attributes (01-12) informs how many parts will be occupied for each column. Columns will try to expand if over spaces to be occupied.

```html
<div class="wd-col" >
	<div class="wd-col-01">1x</div>
	<div class="wd-col-02">2x</div>
	<div class="wd-col-03">3x</div>
	<div class="wd-col-06">6x</div>
</div>
```

## collection

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-collection|No||

To work it is necessary to define a length (CSS _width_) for the container.

```html
<div class="wd-collection" style="width: 500px;" >
	<div>Box #1</div>
	<div>Box #2</div>
	<div>Box #3</div>
	<div>Box #4</div>
</div>
```

Veja [wd-box](#box) para variar o tamanho do container interno.

## columns

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-columns|No|Text in two columns.|
|wd-columns-3|No|Text in three columns.|
|wd-columns-4|No|Text in four columns.|
|wd-columns-none|No|Overrides behavior when inherited from a parent container.|

When applied to a parent container, inheriting the style will no longer apply the behavior to the following elements: `h1`, `h2` and `h3`.

```html
<section class="wd-columns">
	<h2>Lorem Ipsum</h2>

	<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras quis quam at magna malesuada viverra sit amet vel arcu. Donec tincidunt arcu porta elit ultrices.</p>

	<table border="1">
		<caption>Table</caption>
		<thead><tr><th>Head</th><th>Head</th><th>Head</th></tr></thead>
		<tbody><tr><td>Body</td><td>Body</td><td>Body</td></tr></tbody>
	</table>

	<h4>Lorem ipsum</h4>

	<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras quis quam at magna malesuada viverra sit amet vel arcu. Donec tincidunt arcu porta elit ultrices.</p>

	<p class="wd-columns-none">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras quis quam at magna malesuada viverra sit amet vel arcu. Donec tincidunt arcu porta elit ultrices.</blockquote>

	<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras quis quam at magna malesuada viverra sit amet vel arcu. Donec tincidunt arcu porta elit ultrices.</p>

</section>
```

## fg

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-fg-black|Yes||
|wd-fg-blue|Yes||
|wd-fg-brown|Yes||
|wd-fg-green|Yes||
|wd-fg-grey|Yes||
|wd-fg-orange|Yes||
|wd-fg-pink|Yes||
|wd-fg-purple|Yes||
|wd-fg-red|Yes||
|wd-fg-white|Yes||
|wd-fg-yellow|Yes||

```html
<p class="wd-fg-blue"><span class="wd-fg-red">Lorem ipsum</span> dolor sit amet, consectetur adipiscing elit. Cras quis quam at magna malesuada viverra sit amet vel arcu. Donec tincidunt arcu porta elit ultrices.</p>
```

## flyer

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-flyer|No||

Suggested to organize information containing header, content and footer without much sophistication.

```html
<article class="wd-flyer wd-border">

	<header class="wd-bg-blue">
		<h3>Header</h3>
	</header>

	<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur lobortis, orci ut consectetur semper, magna turpis rhoncus est, mollis porttitor ligula est vehicula dui. Duis mattis nunc ac feugiat tempus.</p>

	<p>Donec tempus sapien vitae dui iaculis, a elementum quam lacinia. Vivamus consectetur rutrum enim nec rutrum. Mauris placerat malesuada odio sed lobortis. Praesent tincidunt ante sed nulla pellentesque elementum.</p>

	<footer class="wd-bg-blue">Footer</footer>

</article>
```

## footer

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-footer|No|Fixes the element at the base of the parent container (_sticky_ mode).|
|wd-footer-fixed|No|Fixes the element at the base of the document body (_fixed_ mode).|

- The effect becomes effective if the element is below the content.
- For the `fixed` parameter, the container must be a child of the _body_ element.
- It is recommended to apply a background color to the element.

```html
<article style="height: 150px; overflow: auto;">

	<header>
		<h3>Header</h3>
	</header>

	<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur lobortis, orci ut consectetur semper, magna turpis rhoncus est, mollis porttitor ligula est vehicula dui. Duis mattis nunc ac feugiat tempus.</p>

	<p>Donec tempus sapien vitae dui iaculis, a elementum quam lacinia. Vivamus consectetur rutrum enim nec rutrum. Mauris placerat malesuada odio sed lobortis. Praesent tincidunt ante sed nulla pellentesque elementum.</p>

	<footer class="wd-footer wd-bg-blue">Footer</footer>

</article>
```

## form

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-form|No|Formats the form fields (label and field) inline.|
|wd-form-col|No|Formats the form fields (label and field) in column.|
|wd-form-grid|No|Formats the form fields (label and field) in line grouped in a three-column grid.|

The leaflet elements, the field and the respective label, must be grouped in containers.

```html
<div class="wd-form">

	<div>
		<label for="form1">Form 1</label>
		<input type="text" id="form1" />
	</div>

	<div>
		<label><input type="checkbox" /> Check 1</label>
	</div>

	<div>
		<label for="form3">Form 3</label>
		<input type="time" id="form3" />
	</div>

	<div>
		<button type="button">OK</button>
	</div>

</div>
```




## grid

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-grid|No|Parent container with horizontal distribution.|
|wd-grid-left|No|Parent container with mixed distribution (horizontal and vertical) with main content on the left.|
|wd-grid-right|No|Parent container with mixed distribution (horizontal and vertical) with main content on the right.|
|wd-grid-main|No|Child container for main content (center, left or right).|
|wd-grid-menu|No|Child container for secondary content (left or top).|
|wd-grid-side|No|Child container for secondary content (right or bottom).|

Positioning of child containers:

|Parent|Children|Row|Column|
|:----:|:------:|:-:|:----:|
|wd-grid|wd-grid-menu|1-1|1-1|
|wd-grid|wd-grid-main|1-1|2-2|
|wd-grid|wd-grid-side|1-1|3-3|
|wd-grid-left|wd-grid-menu|1-1|1-3|
|wd-grid-left|wd-grid-main|2-2|1-2|
|wd-grid-left|wd-grid-side|2-2|3-3|
|wd-grid-right|wd-grid-menu|1-1|1-1|
|wd-grid-right|wd-grid-main|1-1|2-3|
|wd-grid-right|wd-grid-side|2-2|1-3|

The end columns (1 and 3) occupy 20% of the parent container.

In the `wd-grid-left` and `wd-grid-right` attributes the _menu_ and _side_ children are optional, respectively. The references (_left_, _right_) of the parent container's attributes refer to the position of the _main_ child.

In case of a small screen (`< 600px`), the _menu_, _main_ and _side_ containers will be vertically aligned. For the `wd-grid` attribute, on a medium screen (`600px <= size < 768px`), the children will be distributed in the same way as the `wd-grid-right` attribute.


```html
<section class="wd-grid">
	<aside class="wd-grid-side">
		<h4>SIDE</h4>
	</aside>
	<aside class="wd-grid-menu">
		<h4>MENU</h4>
	</aside>
	<article class="wd-grid-main">
		<h4>MAIN</h4>
	</article>
</section>
```

## header

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-header|No|Fixes the element on top of the parent container (_sticky_ mode).|
|wd-header-fixed|No|Fixes the element at the top of the document body (_fixed_ mode).|

- The effect becomes effective if the element is above the content.
- For the `fixed` parameter, the container must be a child of the _body_ element.
- It is recommended to apply a background color to the element.


```html
<article style="height: 150px; overflow: auto;">

	<header class="wd-header wd-bg-blue">
		<h3>Header</h3>
	</header>

	<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur lobortis, orci ut consectetur semper, magna turpis rhoncus est, mollis porttitor ligula est vehicula dui. Duis mattis nunc ac feugiat tempus.</p>

	<p>Donec tempus sapien vitae dui iaculis, a elementum quam lacinia. Vivamus consectetur rutrum enim nec rutrum. Mauris placerat malesuada odio sed lobortis. Praesent tincidunt ante sed nulla pellentesque elementum.</p>

	<footer>Footer</footer>

</article>
```

## hgl

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-hgl|Yes||
|wd-hgl-none|No||

```html
<p class="wd-hgl">Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
```

## hidden

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-hidden|No||
|wd-hidden-print|No|The behavior at print time applies.|

```html
<ul>
	<li>You see me and you can print me.</li>
	<li class="wd-hidden">You don't see me and you can't print me.</li>
	<li class="wd-hidden-print">You see me but you can't print me.</li>
</ul>
```

## i

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-i|Yes||
|wd-i-none|No||

```html
<p class="wd-i">Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
```

## icon

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-icon-amazing|No||
|wd-icon-attach|No||
|wd-icon-backward|No||
|wd-icon-battery|No||
|wd-icon-bell|No||
|wd-icon-bookmark|No||
|wd-icon-cam|No||
|wd-icon-cancel|No||
|wd-icon-chart|No||
|wd-icon-clock|No||
|wd-icon-close|No||
|wd-icon-computer|No||
|wd-icon-config|No||
|wd-icon-copy|No||
|wd-icon-custom|No||
|wd-icon-cut|No||
|wd-icon-date|No||
|wd-icon-decrease|No||
|wd-icon-divide|No||
|wd-icon-door|No||
|wd-icon-doubt|No||
|wd-icon-download|No||
|wd-icon-e|No||
|wd-icon-email|No||
|wd-icon-error|No||
|wd-icon-exit|No||
|wd-icon-file|No||
|wd-icon-fixed|No||
|wd-icon-forward|No||
|wd-icon-good|No||
|wd-icon-help|No||
|wd-icon-home|No||
|wd-icon-image|No||
|wd-icon-increase|No||
|wd-icon-info|No||
|wd-icon-key|No||
|wd-icon-left|No||
|wd-icon-link|No||
|wd-icon-list|No||
|wd-icon-locked|No||
|wd-icon-mail|No||
|wd-icon-map|No||
|wd-icon-menu|No||
|wd-icon-minus|No||
|wd-icon-mobile|No||
|wd-icon-money|No||
|wd-icon-music|No||
|wd-icon-n|No||
|wd-icon-ne|No||
|wd-icon-network|No||
|wd-icon-new|No||
|wd-icon-news|No||
|wd-icon-nw|No||
|wd-icon-ok|No||
|wd-icon-open|No||
|wd-icon-paste|No||
|wd-icon-pause|No||
|wd-icon-pen|No||
|wd-icon-phone|No||
|wd-icon-play|No||
|wd-icon-plus|No||
|wd-icon-print|No||
|wd-icon-radio|No||
|wd-icon-rec|No||
|wd-icon-reload|No||
|wd-icon-right|No||
|wd-icon-s|No||
|wd-icon-save|No||
|wd-icon-scale|No||
|wd-icon-se|No||
|wd-icon-search|No||
|wd-icon-silence|No||
|wd-icon-sound|No||
|wd-icon-stop|No||
|wd-icon-sw|No||
|wd-icon-talk|No||
|wd-icon-target|No||
|wd-icon-time|No||
|wd-icon-times|No||
|wd-icon-trash|No||
|wd-icon-tv|No||
|wd-icon-unlocked|No||
|wd-icon-upload|No||
|wd-icon-user|No||
|wd-icon-users|No||
|wd-icon-video|No||
|wd-icon-voice|No||
|wd-icon-w|No||
|wd-icon-warn|No||
|wd-icon-weather|No||
|wd-icon-www|No||

The parameter attempts to describe the type of icon to be displayed, if available by the browser.

```html
<button type="button" class="wd-icon-menu">Menu</button>
<button type="button" class="wd-icon-email">e-mail</button>
<button type="button" class="wd-icon-ok">OK</button>
```

## invisible

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-invisible|No||
|wd-invisible-box|No|The behavior is applied when the mouse rests on the parent container.|
|wd-invisible-print|No|The behavior at print time applies.|

```html
<ul>
	<li>You see me and you can print me.</li>
	<li class="wd-invisible">You don't see me and you can't print me.</li>
	<li class="wd-invisible-print">You see me but you can't print me.</li>
	<li class="wd-invisible-box">You see me, but my father hides me from the mouse.</li>
</ul>
```

## itemize

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-itemize|No||
|wd-itemize-item|No|Subdivide a paragraph (second level).|
|wd-itemize-subitem|No|Subdivide a paragraph subdivision (third level).|
|wd-itemize-none|No|Ignores paragraph itemization.|

Enumerates the child paragraphs (`p`) of a container, adding an integer at the beginning of the paragraph text showing its sequentiality (see [wd-read](WD-CSS-Style-Properties#read)):

```html
<div class="wd-itemize">
	<p>Paragraph 1.</p>
	<p>Paragraph 2.</p>
	<p>Paragraph 3.</p>
</div>
```

if there is **only one paragraph**, its sequential numbering will not be displayed.

To ignore paragraph itemization, use the `wd-itemize-none` attribute:

```html
<div class="wd-itemize">
	<p>Paragraph 1.</p>
	<p class="wd-itemize-none">Paragraph.</p>
	<p>Paragraph 2.</p>
</div>
```

To add a subdivision to the paragraph, you need to use the `wd-itemize-item` attribute after a paragraph:

```html
<div class="wd-itemize">
	<p>Paragraph 1.</p>
	<p>Paragraph 2.</p>
	<p class="wd-itemize-item">Paragraph 2.1.</p>
	<p class="wd-itemize-item">Paragraph 2.2.</p>
	<p class="wd-itemize-item">Paragraph 2.3.</p>
	<p>Paragraph 3.</p>
</div>
```

To split a subparagraph, add the `wd-itemize-subitem` attribute to the paragraph following the one containing the `wd-itemize-item` attribute:

```html
<div class="wd-itemize">
	<p>Paragraph 1</p>
	<p>Paragraph 1</p>
	<p class="wd-itemize-item">Paragraph 2</p>
	<p class="wd-itemize-subitem">Paragraph 3</p>
	<p class="wd-itemize-subitem">Paragraph 3</p>
	<p class="wd-itemize-subitem">Paragraph 3</p>
	<p class="wd-itemize-item">Paragraph 2</p>
	<p class="wd-itemize-subitem">Paragraph 3</p>
	<p class="wd-itemize-subitem">Paragraph 3</p>
	<p class="wd-itemize-item">Paragraph 2</p>
	<p>Paragraph 1</p>
	<p>Paragraph 1</p>
</div>
```

### itemize and read

When using the [wd-read](#read) attribute, tables (_caption_ element), figures (_figcaption_ element) and headers (_h3-5_ elements) are numbered automatically.

The `wd-itemize-none` attribute will also work to ignore the numbering of items itemized by the [wd-read](#read) attribute.

Figures and tables numbered by the [wd-read](#read) attribute are displayed by adding the words _Figure_ and _Table_ at the beginning of the text of the _figcaption_ and _caption_ elements, respectively.

You can change the default label value per custom style sheet by setting the `--var-itemize-table`, `--var-itemize-figure`, `--var-itemize-audio`, `--var-itemize-video` and `--var-itemize-picture` variables as appropriate within the `root` scope:

```css
:root {
	--var-itemize-table:   "Table Label";
	--var-itemize-figure:  "Figure Label";
	--var-itemize-audio:   "Audio Label";
	--var-itemize-video:   "Video Label";
	--var-itemize-picture: "Picture Label";
}
```

## margin

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-margin|Yes||
|wd-margin-e|Yes||
|wd-margin-h|Yes||
|wd-margin-n|Yes||
|wd-margin-none|No||
|wd-margin-s|Yes||
|wd-margin-v|Yes||
|wd-margin-w|Yes||
|wd-margin-x|Yes||
|wd-margin-x-e|Yes||
|wd-margin-x-h|Yes||
|wd-margin-x-n|Yes||
|wd-margin-x-s|Yes||
|wd-margin-x-v|Yes||
|wd-margin-x-w|Yes||
|wd-margin-xx|Yes||
|wd-margin-xx-e|Yes||
|wd-margin-xx-h|Yes||
|wd-margin-xx-n|Yes||
|wd-margin-xx-s|Yes||
|wd-margin-xx-v|Yes||
|wd-margin-xx-w|Yes||

```html
<div class="wd-align-center">
	<div class="wd-border wd-border-child wd-bg-blue">
		<div class="wd-margin wd-bg-base">Border</div>
	</div>
	<div class="wd-border wd-border-child wd-bg-blue">
		<div class="wd-margin-x wd-bg-base">Border extra</div>
	</div>
	<div class="wd-border wd-border-child wd-bg-blue">
		<div class="wd-margin-xx wd-bg-base">Border extra extra</div>
	</div>
	<div class="wd-border wd-border-child wd-bg-blue">
		<div class="wd-margin-x-s wd-bg-base">Border bottom</div>
	</div>
	<div class="wd-border wd-border-child wd-bg-blue">
		<div class="wd-margin-x-v wd-bg-base">Border vertical</div>
	</div>
	<div class="wd-border wd-border-child wd-bg-blue">
		<div class="wd-margin-x-n wd-bg-base">Border top</div>
	</div>
	<div class="wd-border wd-border-child wd-bg-blue">
		<div class="wd-margin-x-e wd-bg-base">Border right</div>
	</div>
	<div class="wd-border wd-border-child wd-bg-blue">
		<div class="wd-margin-x-h wd-bg-base">Border horizontal</div>
	</div>
	<div class="wd-border wd-border-child wd-bg-blue">
		<div class="wd-margin-x-w wd-bg-base">Border left</div>
	</div>
</div>
```

<!--FIXME
## math

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-math|No||
|wd-math-counter|No||
|wd-math-fraction|No||
|wd-math-indexes|No||
|wd-math-limits|No||
|wd-math-root|No||
|wd-math-subfraction|No||
|wd-math-text|No||

The styling inside the container that receives the attribute is represented by the following HTML elements:

|Element|Description|
|:-----:|:----------|

-->

## modal

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-modal|No||

The background (modal) will be displayed when using the `wd-open` attribute together.

```html
<div class="wd-modal">
	<p class="wd-bg-base wd-place-c">You do not see me.</p>
</div>

<div class="wd-modal wd-open">
	<p class="wd-bg-base wd-place-c">You see me.</p>
</div>
```

## nav

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-nav-block|No|Vertical browser.|
|wd-nav-right|No|Sets the first element of the group to be right-aligned.|
|wd-nav-spread|No|Browser spread evenly.|

The links or actions assigned to the _nav_ element must be simple child elements (_span_, _a_, _div_), it is not necessary to establish them in lists.

The attributes `wd-nav-block` and `wd-nav-spread` are optional and must be used when the intention is to change their default behavior (inline).

The `wd-nav-right` attribute must be applied to the child element and will define the first element of the group to be right-aligned.

```html
<h3>Default</h3>
<nav>
	<span>Item 1</span>
	<a href="#">Item 2</a>
	<div>Item 3</div>
</nav>

<h3>Block</h3>
<nav class="wd-nav-block">
	<span>Item 1</span>
	<a href="#">Item 2</a>
	<div>Item 3</div>
</nav>

<h3>Spread</h3>
<nav class="wd-nav-spread">
	<span>Item 1</span>
	<a href="#">Item 2</a>
	<div>Item 3</div>
</nav>

<h3>Right</h3>
<nav>
	<span>Item 1</span>
	<a href="#" class="wd-nav-right">Item 2</a>
	<div>Item 3</div>
</nav>
```

## opaque

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-opaque|Yes||
|wd-opaque-enter|Yes|Applies the style on mouse input.|
|wd-opaque-in|No|Applies the style on mouseover to the parent container.|
|wd-opaque-leave|Yes|Applies the style on mouse-out.|
|wd-opaque-none|No||
|wd-opaque-out|No|Applies the mouse-over style to the parent container.|

```html
<div class="wd-margin-xx-child wd-border-child wd-align-center">
	<div class="wd-opaque">Main</div>
	<div class="wd-opaque-enter">Enter</div>
	<div class="wd-opaque-leave">Leave</div>
	<div style="position: relative; height: 100px;" class="wd-border-child wd-padd-child">
		<div class="wd-opaque-in wd-place-w">IN</div>
		<div class="wd-opaque-out wd-place-e">OUT</div>
	</div>
</div>
```

## open

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-open|No|It only works in conjunction with other attributes.|

See [modal](#modal), [tip](#tip) and [window](#window).

To manipulate the attribute dynamically, see [css](WD-JS-DOM-Tools#css) or [data-wd-css](WD-ATTR-CSS-Tool).

## padd

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-padd|Yes||
|wd-padd-e|Yes||
|wd-padd-h|Yes||
|wd-padd-n|Yes||
|wd-padd-none|No||
|wd-padd-s|Yes||
|wd-padd-v|Yes||
|wd-padd-w|Yes||
|wd-padd-x|Yes||
|wd-padd-x-e|Yes||
|wd-padd-x-h|Yes||
|wd-padd-x-n|Yes||
|wd-padd-x-s|Yes||
|wd-padd-x-v|Yes||
|wd-padd-x-w|Yes||
|wd-padd-xx|Yes||
|wd-padd-xx-e|Yes||
|wd-padd-xx-h|Yes||
|wd-padd-xx-n|Yes||
|wd-padd-xx-s|Yes||
|wd-padd-xx-v|Yes||
|wd-padd-xx-w|Yes||

```html
<div class="wd-align-justify">
	<div class="wd-padd wd-border">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur lobortis, orci ut consectetur semper, magna turpis rhoncus est, mollis porttitor ligula est vehicula dui. Duis mattis nunc ac feugiat tempus.</div>

	<div class="wd-padd-x wd-border">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur lobortis, orci ut consectetur semper, magna turpis rhoncus est, mollis porttitor ligula est vehicula dui. Duis mattis nunc ac feugiat tempus.</div>

	<div class="wd-padd-xx wd-border">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur lobortis, orci ut consectetur semper, magna turpis rhoncus est, mollis porttitor ligula est vehicula dui. Duis mattis nunc ac feugiat tempus.</div>

	<div class="wd-padd-x-s wd-border">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur lobortis, orci ut consectetur semper, magna turpis rhoncus est, mollis porttitor ligula est vehicula dui. Duis mattis nunc ac feugiat tempus.</div>

	<div class="wd-padd-x-v wd-border">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur lobortis, orci ut consectetur semper, magna turpis rhoncus est, mollis porttitor ligula est vehicula dui. Duis mattis nunc ac feugiat tempus.</div>

	<div class="wd-padd-x-n wd-border">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur lobortis, orci ut consectetur semper, magna turpis rhoncus est, mollis porttitor ligula est vehicula dui. Duis mattis nunc ac feugiat tempus.</div>

	<div class="wd-padd-x-e wd-border">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur lobortis, orci ut consectetur semper, magna turpis rhoncus est, mollis porttitor ligula est vehicula dui. Duis mattis nunc ac feugiat tempus.</div>

	<div class="wd-padd-x-h wd-border">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur lobortis, orci ut consectetur semper, magna turpis rhoncus est, mollis porttitor ligula est vehicula dui. Duis mattis nunc ac feugiat tempus.</div>

	<div class="wd-padd-x-w wd-border">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur lobortis, orci ut consectetur semper, magna turpis rhoncus est, mollis porttitor ligula est vehicula dui. Duis mattis nunc ac feugiat tempus.</div>
</div>
```

## place

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-place-c|No||
|wd-place-e|No||
|wd-place-n|No||
|wd-place-ne|No||
|wd-place-nw|No||
|wd-place-s|No||
|wd-place-se|No||
|wd-place-sw|No||
|wd-place-w|No||

The parent container cannot have static placement.

```html
<div style="height: 150px; position: relative;" class="wd-bg-grey-child wd-border">
	<div class="wd-place-n">N</div>
	<div class="wd-place-e">E</div>
	<div class="wd-place-s">S</div>
	<div class="wd-place-w">W</div>
	<div class="wd-place-c">C</div>
	<div class="wd-place-ne">NE</div>
	<div class="wd-place-nw">NW</div>
	<div class="wd-place-se">SE</div>
	<div class="wd-place-sw">SW</div>
</div>
```

## post

|Attribute|Child|Obs|
|:-------:|:---:|:-:|
|wd-post|No|Container to accommodate image and message.|
|wd-post-input|No|Container to accommodate incoming message and image.|
|wd-post-output|No|Container to accommodate outgoing message and image.|

The styling inside the container that receives the attribute is represented by the following HTML elements:

|Element|Description|
|:-----:|:----------|
|img|Defines the image that represents the source of the message.|
|div|Defines the message content.|
|header|Intended for creating a post header.|
|time|Destined to set the posting time.|

```html
<article id="post" class="wd-post">
	<header>My Header</header>
	<div>My message.</div>
	<time>2015-02-14</time>
	<img src="image.png" />
</article>

<article class="wd-post-output">
	<header>User 1</header>
	<div>Hi!</div>
	<img src="image.png"/>
	<time>15:45</time>
</article>

<article class="wd-post-input">
	<header>User 2</header>
	<div>Hi</div>
	<img src="image.png"/>
	<time>15:46</time>
</article>
```

## radius

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-radius|Yes||
|wd-radius-e|Yes||
|wd-radius-n|Yes||
|wd-radius-ne|Yes||
|wd-radius-none|No||
|wd-radius-nw|Yes||
|wd-radius-s|Yes||
|wd-radius-se|Yes||
|wd-radius-sw|Yes||
|wd-radius-w|Yes||

```html
<div class="wd-margin-x-child wd-bg-black-child wd-align-center wd-size-xxlarge">
	<div class="wd-radius">Style</div>
	<div class="wd-radius-s">Style-S</div>
	<div class="wd-radius-se">Style-SE</div>
	<div class="wd-radius-sw">Style-SW</div>
	<div class="wd-radius-n">Style-N</div>
	<div class="wd-radius-ne">Style-NE</div>
	<div class="wd-radius-nw">Style-NW</div>
	<div class="wd-radius-w">Style-W</div>
	<div class="wd-radius-e">Style-S</div>
</div>
```

## ratio

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-ratio|No|Screen (suffers adaptation according to the screen)|
|wd-ratio-1-1|No|Square (1:1)|
|wd-ratio-1-2|No|height &gt; width (1:2)|
|wd-ratio-13-6|No|height &lt; width (13:6)|
|wd-ratio-16-9|No|height &lt; width (16:9)|
|wd-ratio-19-9|No|height &lt; width (19:9)|
|wd-ratio-2-1|No|height &lt; width (2:1)|
|wd-ratio-20-9|No|height &lt; width (20:9)|
|wd-ratio-3-4|No|height &gt; width (3:4)|
|wd-ratio-4-3|No|height &lt; width (4:3)|
|wd-ratio-5-8|No|height &gt; width (5:8)|
|wd-ratio-6-13|No|height &gt; width (6:13:)|
|wd-ratio-8-5|No|height &lt; width (8:5)|
|wd-ratio-9-16|No|height &gt; width (9:16)|
|wd-ratio-9-19|No|height &gt; width (9:19)|
|wd-ratio-9-20|No|height &gt; width (9:20)|
|wd-ratio-h|No|if height &lt; width, behaves like `wd-ratio`, otherwise inverts orientation when fitting to screen.|
|wd-ratio-v|No|if height &gt; width, behaves like `wd-ratio`, otherwise inverts orientation when fitting to screen.|

You must set the image size (`width`).

```
<img src="xxxx.png" style="width: 40%;" alt="example" class="wd-ratio"/>
```

## read

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-read|No||

The styling inside the container that receives the attribute is represented by the following HTML elements:

|Element|Description|Note|
|:-----:|:----------|:---|
|p|Defines a paragraph.|Without numbering, see [wd-itemize](#itemize).|
|h1|Defines a title for the document.|Without numbering.|
|h2|Defines a subtitle for the document.|Without numbering.|
|h3|Defines a chapter for the document.|First level.|
|h4|Defines subdivisions for the document chapter.|Second level.|
|h5|Defines subdivisions for the document chapter.|Third level.|
|h6|Defines subdivisions for the document chapter.|Without numbering.|
|table/caption|Defines a table and its label.|See [wd-itemize](#itemize-and-read).|
|blockquote|Defines a long quote.|Without numbering.|
|figure/figcaption|Defines the container for the image and its label.|See [wd-itemize](#itemize-and-read).|
|ol|Defines ordered list.|Lowercase alphabetic.|
|ul|Defines unordered list.|Default behavior.|
|audio|Defines an audio element media.|See [wd-itemize](#itemize-and-read).|
|video|Defines a audio element media.|See [wd-itemize](#itemize-and-read).|
|picture|Defines a picture element media.|See [wd-itemize](#itemize-and-read).|
|span|Defines a caption for media elements when placed immediately after the respective element.|See [wd-itemize](#itemize-and-read).|
|math|Defines a block for mathematical notation (if `display=block`).|


The following elements are automatically numbered (integer) sequentially within the parent element:

|Element|Example|
|:-----:|:------|
|h3|**1** First Level Chapter.|
|h4|**1.1** Second Level Chapter.|
|h5|**1.1.1** Third Level Chapter.|
|caption|<b>Table 1 - </b>Table label.|
|figcaption|<b>Figure 1 - </b>Figure label.|
|audio + span|<b>Audio 1 - </b>Audio label.|
|video + span|<b>Video 1 - </b>Video label.|
|picture + span|<b>Picture 1 - </b>Picture label.|
|math[display=block]|math (1)|

See the [wd-itemize](#itemize) attribute to enable numbering of paragraphs, bypass automatic itemization of elements, change the default caption of tables and figures, and create subparagraphs.

Because the media elements do not contain a specific element for subtitles, as an alternative media, the `span` element is used right after the specified element to meet this need.


```html
<article class="wd-read">
	<h1>My Title</h1>

	<h2>My Subtitle</h2>

	<p>Paragraph with indentation on the first line.</p>

	<h3>First level chapter.</h3>

	<h4>Second level chapter.</h4>

	<h5>Third level chapter.</h5>

	<h6>Fourth level chapter, unnumbered.</h6>

	<table border="1">
		<caption>Table description.</caption>
		<thead><tr><th>Head</th><th>Head</th><th>Head</th></tr></thead>
		<tbody><tr><td>Body</td><td>Body</td><td>Body</td></tr></tbody>
	</table>

	<figure>
		<img src="xxxxx.png" alt="Exemplary figure." />
		<figcaption>Figure description.</figcaption>
	</figure>

	<blockquote>Long quote offset right.</blockquote>

	<ul>
		<li>Item 1</li>
		<li>Item 2</li>
		<li>Item 3</li>
	</ul>

	<ol>
		<li>Item 1</li>
		<li>Item 2</li>
		<li>Item 3</li>
	</ol>

	<audio>
		<source src="xxxx.ogg" type="audio/ogg" />
	</audio>
	<span>Audio description.</span>

	<video>
		<source src="xxxx.ogg" type="video/ogg" />
	</video>
	<span>Video description.</span>

	<picture >
		<source srcset="yyyy.png" >
		<img src="xxxx.png" >
	</picture>
	<span>Picture description.</span>

	<math display="block">
		<msup><mi>c</mi><mo>2</mo></msup>
		<mo>=</mo>
		<msup><mi>a</mi><mo>2</mo></msup>
		<mo>+</mo>
		<msup><mi>b</mi><mo>2</mo></msup>
	</math>

</article>
```

## s

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-s|Yes||
|wd-s-none|No||

```html
<p class="wd-s">Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
```

## shadow

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-shadow|Yes||
|wd-shadow-enter|Yes|Applies the style on mouse input.|
|wd-shadow-in|No|Applies the style on mouseover to the parent container.|
|wd-shadow-leave|Yes|Applies the style on mouse-out.|
|wd-shadow-none|No||
|wd-shadow-out|No|Applies the mouse-over style to the parent container.|

```html
<div class="wd-margin-xx-child wd-border-child wd-align-center">
	<div class="wd-shadow">Main</div>
	<div class="wd-shadow-enter">Enter</div>
	<div class="wd-shadow-leave">Leave</div>
	<div style="position: relative; height: 100px;" class="wd-border-child wd-padd-child">
		<div class="wd-shadow-in wd-place-w">IN</div>
		<div class="wd-shadow-out wd-place-e">OUT</div>
	</div>
</div>
```

## size

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-size-large|Yes||
|wd-size-larger|Yes||
|wd-size-medium|Yes||
|wd-size-small|Yes||
|wd-size-smaller|Yes||
|wd-size-xlarge|Yes||
|wd-size-xsmall|Yes||
|wd-size-xxlarge|Yes||
|wd-size-xxsmall|Yes||


```html
<p>
	<span class="wd-size-xxsmall">xxsmall</span>
	<span class="wd-size-xsmall">xsmall</span>
	<span class="wd-size-small">small</span>
	<span class="wd-size-smaller">smaller</span>
	<span class="wd-size-medium">medium</span>
	<span class="wd-size-larger">larger</span>
	<span class="wd-size-large">large</span>
	<span class="wd-size-xlarge">xlarge</span>
	<span class="wd-size-xxlarge">xxlarge</span>
</p>
```

## table

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-table-b-01|No||
|wd-table-b-02|No||
|wd-table-b-03|No||
|wd-table-b-04|No||
|wd-table-b-05|No||
|wd-table-b-06|No||
|wd-table-b-07|No||
|wd-table-b-08|No||
|wd-table-b-09|No||
|wd-table-b-10|No||
|wd-table-b-11|No||
|wd-table-b-12|No||
|wd-table-blue-01|No||
|wd-table-blue-02|No||
|wd-table-blue-03|No||
|wd-table-blue-04|No||
|wd-table-blue-05|No||
|wd-table-blue-06|No||
|wd-table-blue-07|No||
|wd-table-blue-08|No||
|wd-table-blue-09|No||
|wd-table-blue-10|No||
|wd-table-blue-11|No||
|wd-table-blue-12|No||
|wd-table-center-01|No||
|wd-table-center-02|No||
|wd-table-center-03|No||
|wd-table-center-04|No||
|wd-table-center-05|No||
|wd-table-center-06|No||
|wd-table-center-07|No||
|wd-table-center-08|No||
|wd-table-center-09|No||
|wd-table-center-10|No||
|wd-table-center-11|No||
|wd-table-center-12|No||
|wd-table-green-01|No||
|wd-table-green-02|No||
|wd-table-green-03|No||
|wd-table-green-04|No||
|wd-table-green-05|No||
|wd-table-green-06|No||
|wd-table-green-07|No||
|wd-table-green-08|No||
|wd-table-green-09|No||
|wd-table-green-10|No||
|wd-table-green-11|No||
|wd-table-green-12|No||
|wd-table-hgl-01|No||
|wd-table-hgl-02|No||
|wd-table-hgl-03|No||
|wd-table-hgl-04|No||
|wd-table-hgl-05|No||
|wd-table-hgl-06|No||
|wd-table-hgl-07|No||
|wd-table-hgl-08|No||
|wd-table-hgl-09|No||
|wd-table-hgl-10|No||
|wd-table-hgl-11|No||
|wd-table-hgl-12|No||
|wd-table-i-01|No||
|wd-table-i-02|No||
|wd-table-i-03|No||
|wd-table-i-04|No||
|wd-table-i-05|No||
|wd-table-i-06|No||
|wd-table-i-07|No||
|wd-table-i-08|No||
|wd-table-i-09|No||
|wd-table-i-10|No||
|wd-table-i-11|No||
|wd-table-i-12|No||
|wd-table-left-01|No||
|wd-table-left-02|No||
|wd-table-left-03|No||
|wd-table-left-04|No||
|wd-table-left-05|No||
|wd-table-left-06|No||
|wd-table-left-07|No||
|wd-table-left-08|No||
|wd-table-left-09|No||
|wd-table-left-10|No||
|wd-table-left-11|No||
|wd-table-left-12|No||
|wd-table-red-01|No||
|wd-table-red-02|No||
|wd-table-red-03|No||
|wd-table-red-04|No||
|wd-table-red-05|No||
|wd-table-red-06|No||
|wd-table-red-07|No||
|wd-table-red-08|No||
|wd-table-red-09|No||
|wd-table-red-10|No||
|wd-table-red-11|No||
|wd-table-red-12|No||
|wd-table-right-01|No||
|wd-table-right-02|No||
|wd-table-right-03|No||
|wd-table-right-04|No||
|wd-table-right-05|No||
|wd-table-right-06|No||
|wd-table-right-07|No||
|wd-table-right-08|No||
|wd-table-right-09|No||
|wd-table-right-10|No||
|wd-table-right-11|No||
|wd-table-right-12|No||

The purpose of the attribute is to provide basic formatting to the columns of a table. Possible configurations are listed in the table below:

|Parameter|Description|
|:-------:|:----------|
|left|Aligns the contents of the column to the left.|
|right|Aligns the contents of the column to the right.|
|center|Centers the column content.|
|b|Applies bold to column content.|
|i|Applies italics to column content.|
|hgl|Highlights the column area.|
|red|Applies the red color to column contents.|
|green|Applies the green color to column contents.|
|blue|Applies the blue color to column contents.|

When used in HTML tables, the attribute must be inserted in the _thead_, _tbody_ and _tfoot_ elements. When using the `wd-col` attribute, you must insert them in the ancestor container to the one containing the main container. The effect is applied to the second descendant.

The numbers present in the parameters indicate the column (from 01 to 12) where the formatting should be applied.

```html
<table border="1" width="100%">
	<caption>Table</caption>
	<thead>
		<tr>
			<th>Col 1</th><th>Col 2</th><th>Col 3</th><th>Col 4</th><th>Col 5</th>
			<th>Col 6</th><th>Col 7</th><th>Col 8</th><th>Col 9</th><th>Col 10</th>
			</tr>
	</thead>
	<tbody
		class="wd-table-center-01 wd-table-right-02 wd-table-left-03 wd-table-blue-04 wd-table-red-05 wd-table-green-06 wd-table-hgl-07 wd-table-i-08 wd-table-b-09"
	>
		<tr>
			<td>center</td><td>right</td><td>left</td><td>blue</td><td>red</td>
			<td>green</td><td>hgl</td><td>italic</td><td>bold</td><td>default</td>
		</tr>
		<tr>
			<td>center</td><td>right</td><td>left</td><td>blue</td><td>red</td>
			<td>green</td><td>hgl</td><td>italic</td><td>bold</td><td>default</td>
		</tr>
		<tr>
			<td>center</td><td>right</td><td>left</td><td>blue</td><td>red</td>
			<td>green</td><td>hgl</td><td>italic</td><td>bold</td><td>default</td>
		</tr>
	</tbody>
</table>
```

## tip

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-tip|No||
|wd-tip-click-e|No||
|wd-tip-click-n|No||
|wd-tip-click-s|No||
|wd-tip-click-w|No||
|wd-tip-hover-e|No||
|wd-tip-hover-n|No||
|wd-tip-hover-s|No||
|wd-tip-hover-w|No||

The `wd-tip` attribute must be applied to the parent container.

The attributes with the `hover` or `click` parameter must be applied to the child element that will hold the content of the tooltip.

The hint content will be invisible to the user as long as the corresponding action is not provoked. The `hover` parameter will be executed when the mouse rests over the parent container, while the `click` parameter will take effect when the parent container receives the `wd-open` attribute.

```html
<p>
	<span>Lorem ipsum dolor sit</span>
	<span class="wd-tip">
		<b>amet</b>
		<span class="wd-tip-hover-n wd-bg-grey">AMARE</span>
	</span>
	<span>, consectetur adipiscing elit.</span>
</p>

<p>
	<span>Lorem ipsum dolor sit</span>
	<span class="wd-tip wd-open">
		<b>amet</b>
		<span class="wd-tip-click-s wd-bg-grey">AMARE</span>
	</span>
	<span>, consectetur adipiscing elit.</span>
</p>
```

## u

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-u|Yes||
|wd-u-none|No||

```html
<p class="wd-u">Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
```

## upon

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-upon|Yes||
|wd-upon-enter|Yes|Applies the style on mouse input.|

```html
<div class="wd-margin-xx-child wd-border-child wd-align-center">
	<div class="wd-upon">Main</div>
	<div class="wd-upon-enter">Enter</div>
</div>

<table border="1">
	<thead>
		<tr><th>Head</th><th>Head</th><th>Head</th></tr>
	</thead>
	<tbody class="wd-upon-enter-child">
		<tr><td>Body</td><td>Body</td><td>Body</td></tr>
		<tr><td>Body</td><td>Body</td><td>Body</td></tr>
		<tr><td>Body</td><td>Body</td><td>Body</td></tr>
		<tr><td>Body</td><td>Body</td><td>Body</td></tr>
		<tr><td>Body</td><td>Body</td><td>Body</td></tr>
	</tbody>
</table>
```

## version

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-version|No||


```html
<span class="wd-version"></span>
```

## visible

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-visible|No||
|wd-visible-box|No|The behavior is applied when the mouse rests on the parent container.|
|wd-visible-print|No|The behavior at print time applies.|

```html
<style>
.my_hide > * {visibility: hidden;}
</style>

<ul class="my_hide">
	<li>You don't see me and you can't print me.</li>
	<li class="wd-visible">You shouldn't see me or print me, but you can.</li>
	<li class="wd-visible-print">You don't see me and you shouldn't print me, but you can print me.</li>
	<li class="wd-visible-box">You don't see me, but my father shows me to the mouse.</li>
</ul>
```

## wallpaper

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-wallpaper|No|The image will adapt to the container, following it.|
|wd-wallpaper-fixed|No|The image is fixed to the container.|
|wd-wallpaper-photo|No|The image will not adapt to the container, but will follow it.|
|wd-wallpaper-repeat|No|The image will repeat itself across the container, following it.|

To define the background image of the container, you must use the `background-image` style and also define its height.

```html
<section>
	<article style="background-image: url(image.png); height: 200px;" class="wd-wallpaper"        >Main</article>
	<article style="background-image: url(image.png); height: 200px;" class="wd-wallpaper-photo"  >Photo</article>
	<article style="background-image: url(image.png); height: 200px;" class="wd-wallpaper-fixed"  >Fixed</article>
	<article style="background-image: url(image.png); height: 200px;" class="wd-wallpaper-repeat" >Repeat</article>
</section>
```

## window

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-window|No||
|wd-window-bottom|No||
|wd-window-full|No||
|wd-window-left|No||
|wd-window-right|No||
|wd-window-top|No||

The parameter indicates where or how the content window will be displayed. The default is to display it in the center of the screen.

By default, the window is hidden, to show it the `wd-open` attribute must complement the element. It is advisable to add background color to the element.

```html
<div class="wd-window-top wd-bg-red wd-padd">You do not see me.</div>

<div class="wd-window wd-open wd-bg-blue wd-padd">You see me.</div>
```

To use a content window with a modal wall, the window must be a child of the modal wall. In this situation, the `wd-open` attribute should be added to the modal wall and not to the window.

```html
<div class="wd-modal wd-open">
	<div class="wd-window wd-bg-base wd-padd">You see me (with modal).</div>
</div>
```

## zebra

|Attribute|Child|Obs|
|:-------:|:---:|:--|
|wd-zebra|No|Applies the style to child elements.|

```html
<table border="1">
	<thead>
		<tr><th>Head</th><th>Head</th><th>Head</th></tr>
	</thead>
	<tbody class="wd-zebra">
		<tr><td>Body</td><td>Body</td><td>Body</td></tr>
		<tr><td>Body</td><td>Body</td><td>Body</td></tr>
		<tr><td>Body</td><td>Body</td><td>Body</td></tr>
		<tr><td>Body</td><td>Body</td><td>Body</td></tr>
		<tr><td>Body</td><td>Body</td><td>Body</td></tr>
	</tbody>
</table>
```
