# WD JS Number Tools

When informed factorial or percentage values (Strings), the corresponding mathematical value will be assigned, that is, _10%_ will be transformed to _0.1_ and _3!_ will be transformed to _6_.

The initial value cannot be modified by methods or attributes.

To find the description of the tools presented in this section, it is recommended that you read the following topics:

- [Static: lang](WD-JavaScript-Tools#lang)
- [Tools: Number](Tools#number)
- [Types](Types)

## abs

```js
wd(number).abs
```

```js
let a = wd(2048.58);
a.abs; /* returns 2048.58 */
let b = wd("-10%");
b.abs; /* returns 0.1 */
```

## byte

```js
wd(number).byte
```

```js
let a = wd(2048.58);
a.byte; /* returns "2.00kB" */
```

## dec

```js
wd(number).dec
```

```js
let a = wd(2048.58);
a.dec; /* returns 0.58 */
```

## fixed

```js
wd(number).fixed(ldec, lint)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`ldec`|Integer|No|Number of decimal places to display. (default value 0)|
|`lint`|Integer|No|The minimum number of integer characters. (default value 0)|

```js
let p = wd(3.456);
p.fixed();    /* returns "3" */
p.fixed(2);   /* returns "3.46" */
p.fixed(2,2); /* returns "03.46" */
p.fixed(5,3); /* returns "003.45600" */
```

## frac

```js
wd(number).frac
```

```js
let a = wd(2048.58);
a.frac; /* returns "2048 29/50" */
```

## int

```js
wd(number).int
```

```js
let a = wd(2048.58);
a.int;   /* returns 2048 */
```

## locale

```js
wd(number).locale(currency)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`currency`|String|No|Defines the currency code ([ISO 4217](https://www.iso.org/iso-4217-currency-codes.html)).|

If a suitable value for the "currency" argument is given, it will return a monetary value.

```js
let p = wd(1050.456);
/* if wd.lang == "pt-BR": */
p.locale();      /* returns "1.050,456" */
p.locale("BRL"); /* returns "R$ 1.050,46" */
p.locale("USD"); /* returns "US$ 1.050,46" */
/* if wd.lang == "en-US": */
p.locale();      /* returns "1,050.456" */
p.locale("BRL"); /* returns "R$1,050.46" */
p.locale("USD"); /* returns "$1,050.46" */
```

## ntype

```js
wd(number).ntype
```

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
a.ntype; /* returns "+real" */
```

## pow10

```js
wd(number).pow10(width)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`width`|Number|No|Number of decimal places to display.|

```js
let p = wd(3.456);
p.pow10();  /* returns "3.456 x 10⁺⁰" */
p.pow10(2); /* returns "3.46 x 10⁺⁰" */
```

## round

```js
wd(number).round(width);
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`width`|Number|No|Number of decimal places to round (default value 0).|

```js
let p = wd(3.456);
p.round();  /* returns 3 */
p.round(2); /* returns 3.46 */
```

## str

```js
wd(number).str
```

```js
let a = wd(2048.58);
a.str; /* returns "2.0e+3" */
let b = wd("-10%");
b.str; /* returns "-0.10" */
```

## test

```js
wd(number).test(types, ...)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`types`|String|Yes|Types to check.|

The possible values to check are:

|Value|Description|
|:----:|:---------|
|zero|Tests if the value is zero.|
|+infinity|Tests whether the value is infinite and positive.|
|-infinity|Tests whether the value is infinite and negative.|
|infinity|Tests whether the absolute value is infinite.|
|+integer|Tests whether the value is integer and positive.|
|-integer|Tests whether the value is integer and negative.|
|integer|Tests whether the absolute value is an integer.|
|+real|Tests if the value is real and positive.|
|-real|Tests if the value is real and negative.|
|real|Tests if the absolute value is real.|

```js
let a = wd(-4.5);
a.test("-real"); /* returns true */
a.test("real", "zero");  /* returns true */
a.test("+real", "zero"); /* returns false */
```
