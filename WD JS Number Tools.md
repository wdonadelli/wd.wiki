# WD JS Number Tools

When informed factorial or percentage values (Strings), the corresponding mathematical value will be assigned, that is, "10%" will be transformed to `0.1` and "3!" will be transformed to `6`.


## Attributes

Name|JS Type|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|`int`|Number¹|Getter|Returns the integer value.|
|`dec`|Number²|Getter|Returns the decimal value.|
|`abs`|Number|Getter|Returns the absolute value.|
|`ntype`|String|Getter|Returns the type of number.|
|`frac`|String|Getter|Returns the number in fraction format (approximate value).|
|`byte`|String|Getter|Transforms the number (integer) into byte format.|
|`str`|String|Getter|Returns the number in simplified format.|

- ¹ _Integer_
- ² _Float_

Possible values for `ntype` are (strings):
|Value|Example|
|:---:|:----:|
|zero|`0`|
|+infinity|`Infinity`|
|-infinity|`-Infinity`|
|+integer|`3`|
|-integer|`-3`|
|+real|`0.3`|
|-real|`-0.3`|


```js
let a = wd(2048.58);
a.int;   /* returns 2048 */
a.dec;   /* returns 0.58 */
a.abs;   /* returns 2048.58 */
a.ntype; /* returns "+real" */
a.frac;  /* returns "2048 29/50" */
a.byte;  /* returns "2.00kB" */
a.str;   /* returns "2.0e+3" */
let b = wd("-10%");
b.valueOf(); /* returns -0.1 */
b.abs;       /* returns 0.1 */
b.str;       /* returns "-0.10" */
let c = wd("8!");
c.valueOf(); /* returns 40320 */
```

### coin

It is a method that returns a string with currency formatting, in case the browser contemplates the tool. Otherwise, it returns a String in a generic currency format.

```js
coin(currency, locale)
```

`currency`: (optional) It consists of a string representing the currency (e.g. "USD" to US Dollar). If not defined or non-existent, the entered text will be added in front of the return string that will be formatted according to the locale method.

`locale`: (optional)  It consists of a string representing the location (e.g. "pt-BR"). If not set, the location will be the one entered in the lang attribute of the html tag, the value provided by the browser or "en-US"

### e10

It is a method that returns a string in scientific notation.

```js
e10(n, html)
```

`n`: (optional) It indicates the number of decimal places to be displayed in the notation.

`html`: (optional) If true, returns the value in html format, otherwise the return will be in text format.

### fixed

It is a method that sets the minimum number of integers and the number of characters without numerical approximation, returning a String.

```js
fixed(int, frac)
```

`int`: (optional) The minimum number of integer characters.

`frac`: (optional) The number of decimal characters.

### locale

It is a method that returns a string with local numeric formatting, in case the browser contemplates the tool. Otherwise, it will return the number entered in the string format.

```js
locale(locale)
```

`locale`: (optional) The argument serves the same purpose as the [`coin`](#coin) method of the same name.

### round

It is a method that returns the numeric value rounded.

```js
round(n)
```

`n`: (optional) It indicates the number of decimal places to be considered in the rounding. If the argument is omitted, the number will be rounded to the integer above.


