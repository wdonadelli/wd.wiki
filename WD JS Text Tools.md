# WD JS Text Tools

To be considered as `text` type, the value argument must be a String that does not meet the criteria for defining `date`, `time`, `number` or `null` (A String without a printable character is considered a null value).

The initial value cannot be modified by methods or attributes.


### Definitions

|Value|Description|
|:---:|:----------|
|Matrix|List of lists (multidimensional array).|

## Attributes

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|`upper`|String|Getter|Returns uppercase text.|
|`lower`|String|Getter|Returns lowercase text.|
|`caps`|String|Getter|Returns text with the first letter of each word capitalized.|
|`tgl`|String|Getter|Returns text by switching characters between uppercase and lowercase.|
|`clear`|String|Getter|Returns the unaccented text of the alphabet.|
|`camel`|String|Getter|Returns text in "camelCase" format.|
|`dash`|String|Getter|Returns text separated by dashes.|
|`csv`|Array|Getter|Returns text in **CSV** format in a matrix.|
|`trim`|String|Getter|Returns text without unnecessary whitespace.|
|`json`|Object|Getter|Returns text in JSON format in an object.|

The columns of the **CSV** file must be separated by the character `\t` and the lines by the character `\n`:

```csv
Cell00	Cell01	Cell02	Cell03
Cell10	Cell11	Cell12	Cell13
Cell20	Cell21	Cell22	Cell23
Cell30	Cell31	Cell32	Cell33
```

```js
let a = wd("Stella maris");
a.upper; /* returns "STELLA MARIS" */
a.lower; /* returns "stella maris" */
a.caps;  /* returns "Stella Maris" */
a.tgl;   /* returns "sTELLA MARIS" */
a.camel; /* returns "stellaMaris" */
a.dash;  /* returns "stella-maris" */
let b = wd("00\t01\t02\n10\t11\t12");
b.csv;   /* returns [["00", "01", "02"], ["10", "11", "12"]] */
let c = wd("{\"a\": 1, \"b\": \"unus\"}");
c.json;  /* returns {a: 1, b: "unus"} */
```

## Methods

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|[format](#format)|String|Function|Applies the object's attributes in sequence to form a new string.|
|[mask](#mask)|String|Function|Checks the validity and applies a mask to the entered values.|
|[rpl](#rpl)|String|Function|Replaces text fragments.|

### format

```js
wd(text).format(attr...)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`attr`|String|Yes|Name of attributes to call formatting.|


```js
let a = wd("Stella maris");
a.format("dash", "upper"); /* returns "STELLA-MARIS" */
a.format("upper", "dash"); /* returns "s-t-e-l-l-a-m-a-r-i-s" */
```

If no attribute is given, returns null.

### mask

```js
wd(text).mask(check, callback)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`check`|String|Yes|Value to be checked by the mask.|
|`callback`|Function|No|Extra validation function.|

In case of success, it will return a String with the result of applying the mask, otherwise, `null`.

The mask encoding is entered as the textual content and has the following options:

|Code|RegExp|Description|
|:--:|:----:|:----------|
|#|`[0-9]`|Numerical values.|
|@|`[a-zA-ZÀ-ÿ]`|Latin alphabet.|
|*|`.`|Any character.|
|?|None|Mask separator.|

```js
let a = wd("(##) ####-####");
a.mask("4433339999");     /* returns "(44) 3333-9999" */
a.mask("(44) 3333-9999"); /* returns "(44) 3333-9999" */
```

The mask separator (?) has the function of testing several masks in sequence, if the first one informed does not match, it will test the second one and so on.

```js
let a = wd("(##) ####-####?(##) # ####-####");
a.mask("4433339999");  /* returns "(44) 3333-9999" */
a.mask("44833339999"); /* returns "(44) 8 3333-9999" */
let b = wd("0.0#?0.##?#.##");
b.mask(1);   /* returns "0.01" */
b.mask(12);  /* returns "0.12" */
b.mask(123); /* returns "1.23" */
```

The extra check function will receive the matched mask as an argument and should return, depending on the analysis, true for mask validation or false when invalid.

```js
function check(x) {
	let value = wd(x);
	return value.type === "date" ? true : false;
}

let a = wd("##/##/####");
a.mask("15042010", check); /* returns "15/04/2020" */
a.mask("04152010", check); /* returns null */

let b = wd("##/##/####?##.##.####");
a.mask("04152010", check); /* returns "04.15.2010" */

```

To use the encoding characters in the mask, you must insert two backslashes (\\) before the character, except for the mask separator (?).

```js
let a = wd("#\\# *@@@\\*");
a.mask("1$ABC"); /* returns "1# $ABC*" */
```

### rpl

```js
wd(text).rpl(search, change)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`search`|String|Yes|Value to find and replace.|
|`change`|String|Yes|Substitute value.|


```js
let a = wd("Stella maris");
a.rpl("MARIS", "Maris"); /* returns "Stella maris" */
a.rpl("maris", "Maris"); /* returns "Stella Maris" */
```
