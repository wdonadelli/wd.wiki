# WD JS Text Tools

To be considered as `text` type, the value argument must be a String that does not meet the criteria for defining `date`, `time`, `number` or `null` (A String without a printable character is considered a null value).

## Attributes

Name|JS Type|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|`upper`|String|Getter|Returns uppercase text.|
|`lower`|String|Getter|Returns lowercase text.|
|`caps`|String|Getter|Returns text with the first letter of each word capitalized.|
|`tgl`|String|Getter|Returns text by switching characters between uppercase and lowercase.|
|`clear`|String|Getter|Returns the unaccented text of the alphabet.|
|`camel`|String|Getter|Returns text in "camelCase" format.|
|`dash`|String|Getter|Returns text separated by dashes.|
|`csv`|Array|Getter|Returns text in CSV¹ format in a multidimensional array.|
|`trim`|String|Getter|Returns text without unnecessary whitespace.|
|`json`|Object|Getter|Returns text in JSON format in an object.|


- ¹ _The columns of the CSV file must be separated by the character `\t` and the lines by the character `\n`_.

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

## format

```js
wd(text).format(...)
```

Returns the text after applying, in sequence, the attributes informed as arguments. If no arguments match a valid attribute, returns null.

```js
let a = wd("Stella maris");
a.format("dash", "upper"); /* returns "STELLA-MARIS" */
a.format("upper", "dash"); /* returns "s-t-e-l-l-a-m-a-r-i-s" */
```

## mask

```js
wd(text).mask(check, callback)
```

Returns the application of a mask to a given set of characters the information matches the encoding of the mask. It also allows checking after the mask is applied in case an extra analysis is needed.

In case of success, it will return a String with the result of applying the mask, otherwise, `null`.

|Argument|JS Type|Mandatory|Description|
|:------:|:-----:|:-------:|:----------|
|`check`|String|Yes|Value to be checked by the mask.|
|`callback`|Function|No|Extra validation function.|

The mask encoding is entered as the textual content and has the following options:

|Code|RegExp Equivalence|Description|
|:--:|:----------------:|:----------|
|#|`[0-9]`|Numerical values.|
|@|`[a-zA-ZÀ-ÿ]`|Latin alphabet.|
|*|`.`|Any character.|
|?||Mask separator.|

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

## rpl

```js
wd(text).rpl(search, change)
```

Returns the text with the values given in the first argument being replaced by the second.

|Argument|JS Type|Mandatory|Description|
|:------:|:-----:|:-------:|:----------|
|`search`|String|Yes|Value to find and replace.|
|`change`|String|Yes|Substitute value.|


```js
let a = wd("Stella maris");
a.rpl("MARIS", "Maris"); /* returns "Stella maris" */
a.rpl("maris", "Maris"); /* returns "Stella Maris" */
```
