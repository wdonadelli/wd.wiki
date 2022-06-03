# WD JS Date Tools

The time zone effects are disregarded and the value of the argument take the following forms:
    
- `"YYYY-MM-DD"`
- `"MM.DD.YYYY"`
- `"DD/MM/YYYY"`
- JavaScript Date Object

The textual representation of the date must be a valid date, otherwise it will not be treated as a date and a different object will be returned.

The initial value can be modified by attributes.

To find the description of the tools presented in this section, it is recommended that you read the following topics:

- [Definitions: Date and Time](Definitions#date-and-time)
- [Static: lang](WD-JavaScript-Tools#lang)
- [Tools: Date](Tools#date)

## day

```js
wd(date).day
/* shortcut */
wd(date).d
```

```js
let a = wd("2010-04-15");
a.day = 30;
a.day;        /* return 30 */
a.toString(); /* return "2010-04-30" */
a.day = 31;
a.day;        /* return 1 */
a.toString(); /* return "2010-05-01" */
```

## days

```js
wd(date).days
```

```js
let a = wd("2010-01-01");
let b = wd("2010-12-31");
let c = wd("2010-04-15");
a.days; /* returns 1 */
b.days; /* returns 365 */
c.days; /* returns 105 */
```

## length

```js
wd(date).length
```

```js
let a = wd("2010-01-01");
let b = wd("2020-12-31");
a.lenght; /* returns 365 */
b.length; /* returns 366 */
```

## longDay

```js
wd(date).longDay
```

The reference location for the tool's return is the [lang](WD-JavaScript-Tools#lang) static attribute and its value depends on the behavior of the browser.


```js
/* if wd.lang == "en-US" */
let a = wd("2010-04-15");
a.longDay; /* returns "Thursday" */
```

## longMonth

```js
wd(date).longMonth
```

The reference location for the tool's return is the [lang](WD-JavaScript-Tools#lang) static attribute and its value depends on the behavior of the browser.

```js
/* if wd.lang == "en-US" */
let a = wd("2010-04-15");
a.longMonth; /* returns "April" */
```

## month

```js
wd(date).month
/* shortcut */
wd(date).m
```

## shortDay

```js
wd(date).shortDay
```

The reference location for the tool's return is the [lang](WD-JavaScript-Tools#lang) static attribute and its value depends on the behavior of the browser.

```js
/* if wd.lang == "en-US" */
let a = wd("2010-04-15");
a.shortDay; /* returns "Thu" */
```

## shortMonth

```js
wd(date).shortMonth
```

The reference location for the tool's return is the [lang](WD-JavaScript-Tools#lang) static attribute and its value depends on the behavior of the browser.

```js
/* if wd.lang == "en-US" */
let a = wd("2010-04-15");
a.shortMonth; /* returns "Apr" */
```

## size

```js
wd(date).size
```

```js
let a = wd("2010-01-01");
let b = wd("2010-04-01");
let c = wd("2010-02-01");
let d = wd("2020-02-01");
a.size; /* returns 31 */
b.size; /* returns 30 */
c.size; /* returns 28 */
d.size; /* returns 29 */
```

## today

```js
wd(date).today
```

## week

```js
wd(date).week
```

## working

```js
wd(date).working
```

## workingYear

```js
wd(date).workingYear
```

## year

```js
wd(date).year
/* shortcut */
wd(date).y
```












## format

```js
wd(date).format(str)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`str`|String|Yes|String containing the encoding to be displayed.|


The argument consists of a string where an encoding will be inserted to display the object's data, building personalized information. Encoding are shortcuts for object attributes as below:

|Code|Attribute|
|:--:|:-------:|
|`%d`|`day`|
|`%D`|`day` (two digits)|
|`@d`|`today`|
|`@D`|`days`|
|`#d`|`shortDay`|
|`#D`|`longDay`|
|`$d`|`working`|
|`%m`|`month`|
|`%M`|`month` (two digits)|
|`@m`|`size`|
|`#m`|`shortMonth`|
|`#M`|`longMonth`|
|`%y`|`year`|
|`%Y`|`year` (four-digit)|
|`@y`|`week`|
|`@Y`|`length`|
|`$y`|`workingYear`|

```js
let a = wd("15/04/2010");
a.format("@D days have passed out of a total of @Y days.");
/* Returns "105 days have passed out of a total of 365 days." */
```
