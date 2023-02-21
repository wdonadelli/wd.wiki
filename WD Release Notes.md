# WD Release Notes v4

For this version update, some methods and attributes had their functioning, their nomenclature or their concepts changed compared to the previous version.

The most significant change is the complete abandonment of the attempt to make the libraries compatible with the Internet Explorer browser.

We tried not to use tools whose implementation is relatively recent, but it is not possible to guarantee such positioning, which suggests the use of updated browsers.

The current version is practically incompatible with the previous version, which is discontinued due to the difficulty in keeping it running.

Different browsers and versions may give slightly different results.

## Project Versioning Rule

The global versioning of the project is identified from three evolutionary levels that are represented by integers separated by the dot character. From left to right, we have:

|Level|Definition|Description|
|:---:|:--------:|:----------|
|1|Compatibility|Is increased when the library loses compatibility with the previous version, regardless of which package is no longer incompatible.|
|2|Innovation|Is increased when the library gains new tools|
|3|Maintenance|Is increased when the library undergoes corrections or enhancements.|

Each project library (css and js) has its own versioning, except for compatibility (level 1), which is shared by both, even if only one is no longer compatible with the previous version.

The levels inherent to innovation and maintenance (2 and 3) are obtained from the sum of their individual counterparts. For example, if the Javascript library version is 4.1.2 and the CSS library version is 4.0.1, the project version is 4.1.3.

## Previous versions

If you want to follow the evolution of the project, you can consult the previous versions (all discontinued) through the links below:

- [Docs](https://wdonadelli.github.io/wd/docs/)
- [Sources](https://wdonadelli.github.io/wd/v1/wd/source)
- [Labs](https://wdonadelli.github.io/wd/lab/v3)

## Old YouTube Demo Videos (v2)

- [WD Web Libraries - Ordering DOM](https://youtu.be/DcuxvjcYz3U)
- [WD Web Libraries - Search filter](https://youtu.be/7A_kB5yXU7U)
- [WD Web Libraries - Sorting table columns](https://youtu.be/Zfy83ThpUjI)
- [WD Web Libraries - Responsive style](https://youtu.be/lBXmARk2Gp8)
- [WD Web Libraries - Loading external pages](https://youtu.be/ixHghH22Bhs)
- [WD Web Libraries - building standard blocks by repetition](https://youtu.be/Up1B6ZwE89k)
- [WD Web Libraries - Inserting masks](https://youtu.be/R7oTG-KK9yE)

## Updates

### wd v4.4.4 (Under maintenance)

#### wd4.css v4.2.2

##### Maintenance

- Changing the characteristics of the [wd-grid](WD-CSS-Style-Properties#grid) attribute; and
- Changing the characteristics of form fields.

##### Innovation

- Creation of the [wd-version](WD-CSS-Style-Properties#version) attribute to indicate the version of the CSS library;
- Embedding the `audio`, `video` and `picture` media elements and `math`element in the [wd-read](WD-CSS-Style-Properties#read) attribute. Consequently, the variables `wd-itemize-audio`, `wd-itemize-video` and `wd-itemize-picture` were created to define the title of the respective subtitle;
- Change in the [wd-columns](WD-CSS-Style-Properties#columns) attribute regarding the elements that will not be limited to the length of the column and addition of the `wd-columns-3` and `wd-columns-4` attributes;
- Added new elements to the [wd-post](WD-CSS-Style-Properties#post) [wd-code](WD-CSS-Style-Properties#code) class attributes; and
- Creation of the [wd-form](WD-CSS-Style-Properties#form) attribute to pre-format form fields.


#### wd4.js v4.2.2

##### Maintenance

- Code cleanup performed.

##### Innovation

- The [version](WD-JavaScript-Tools#version) attribute now displays the JavaScript library version only and no longer the set of libraries;
- Creation of the [jump](WD-JS-DOM-Tools#jump) method and the [wd-data-jump](WD-ATTR-Jump-Tool) attribute;
- Added the `overlap` attribute to the [load](WD-JS-DOM-Tools#load) method for interactions with the DOM and added such an option to the [data-wd-load](WD-ATTR-Load-Tool) attribute; and
- Creation of the [data-wd-translate](WD-ATTR-Translate-Tool) attribute.







### wd v4.2.2 (2023-01-03)

#### wd4.css v4.1.1

##### Maintenance

- Adjustment of background colors of `header` elements;
- Adjustment in the display of links inside `header` elements; and
- Other adjustments that do not affect the objective of the attributes.

##### Innovation

- Creation of [wd-box](WD-CSS-Style-Properties#box) and [wd-post](WD-CSS-Style-Properties#post) attributes;
- Creation of [wd-grid-left](WD-CSS-Style-Properties#grid), [wd-grid-right](WD-CSS-Style-Properties#grid) attributes and change in the organization of the blocks;
- Creation of [wd-itemize-item](WD-CSS-Style-Properties#itemize), [wd-itemize-subitem](WD-CSS-Style-Properties#itemize) and [wd-itemize-none](WD-CSS-Style-Properties#itemize) attributes; and
- Conceptual change in the [wd-itemize](WD-CSS-Style-Properties#itemize) attribute and addition of itemization and incorporation of other elements in the [wd-read](WD-CSS-Style-Properties#read) attribute.

#### wd4.js v4.1.1

##### Maintenance

- Internal adjustments to improve processes;
- Changing visual elements;
- Changing the reading of the information source of the [data-wd-lang](WD-ATTR-Lang-Tool) attribute; and
- Change in the definition of non-integer natural numbers, from _real_ to _float_, in the [test](WD-JavaScript-Tools#test) and [ntype](WD-JS-Number-Tools#ntype) methods.

##### Innovation

- Creation of the static method [copy](WD-JavaScript-Tools#copy) (experimental);
- Creation of the [csv](WD-JS-Array-Tools#csv) attribute for array-type information;
- Creation of shared [test](WD-JavaScript-Tools#test) method to be used with any type of data (previously it only worked with [numbers](WD-JS-Number-Tools#test)); and
- Creation of the [read](WD-JS-DOM-Tools#read) method for interactions with the DOM.
