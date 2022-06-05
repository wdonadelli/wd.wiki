# WD JS Date Tools

The time zone effects are disregarded and the value of the argument take the following forms:
    
- YYYY-MM-DD
- MM.DD.YYYY
- DD/MM/YYYY
- JavaScript Date Object

The textual representation of the date must be a valid date, otherwise it will not be treated as a date and a different object will be returned.

The initial value can be modified by attributes.

To find the description of the tools presented in this section, it is recommended that you read the following topics:

- [Definitions: Date and Time](Definitions#date-and-time)
- [Static: lang](WD-JavaScript-Tools#lang)
- [Tools: Date](Tools#date)
- [Types](Types)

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

```js
let a = wd("2010-04-15");
a.month = 5;
a.month;      /* return 5 */
a.toString(); /* return "2010-05-15" */
a.month = 13;
a.month;      /* return 1 */
a.toString(); /* return "2011-01-15" */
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

```js
/* if wd.lang == "en-US" */
let data = {};
let date = wd("2010-04-15");
for (let i = 0; i < 8; i++) {
	data[date.longDay] = date.today;
	date.d++;
}
console.log(data);
/* returns
{
	Thursday:  5,
	Friday:    6,
	Saturday:  7,
	Sunday:    1,
	Monday:    2,
	Tuesday:   3,
	Wednesday: 4
} */
```

## week

```js
wd(date).week
```

```js
/* if wd.lang == "en-US" */
let data = {};
let date = wd("2010-01-01");
for (let i = 0; i < 32; i++) {
	let id = "week_"+date.week;
	let pt = date.shortDay;
	if (!(id in data))
		data[id] = {};
	data[id][pt] = date.d;
	date.d++;
}
console.log(data);
/* returns
{
	week_0: {                                             Fri:  1, Sat:  2},
	week_1: {Sun:  3, Mon:  4, Tue:  5, Wed:  6, Thu:  7, Fri:  8, Sat:  9},
	week_2: {Sun: 10, Mon: 11, Tue: 12, Wed: 13, Thu: 14, Fri: 15, Sat: 16},
	week_3: {Sun: 17, Mon: 18, Tue: 19, Wed: 20, Thu: 21, Fri: 22, Sat: 23},
	week_4: {Sun: 24, Mon: 25, Tue: 26, Wed: 27, Thu: 28, Fri: 29, Sat: 30},
	week_5: {Sun: 31, Mon:  1}
} */
```

## working

```js
wd(date).working
```

```js
/* if wd.lang == "en-US" */
let data = {};
let date = wd("2010-01-01");
for (let i = 0; i < 12; i++) {
	let id = date.toString().replace(/\-/g, "_");
	let pt = date.working+" ("+date.shortDay+")";
	data[id] = pt;
	date.d++;
}
console.log(data);
/* returns
{
	2010_01_01: "1 (Fri)",
	2010_01_02: "1 (Sat)",
	​2010_01_03: "1 (Sun)",
	​2010_01_04: "2 (Mon)",
	​2010_01_05: "3 (Tue)",
	​2010_01_06: "4 (Wed)",
	​2010_01_07: "5 (Thu)",
	​2010_01_08: "6 (Fri)",
	​2010_01_09: "6 (Sat)",
	​2010_01_10: "6 (Sun)",
	​2010_01_11: "7 (Mon)",
	​2010_01_12: "8 (Tue)"
} */
```

## workingYear

```js
wd(date).workingYear
```

```js
let data = {};
let date = wd("2017-01-01");
for (let i = 0; i < 6; i++) {
	data["_"+date.y] = date.workingYear;
	date.y++;
}
console.log(data);
/* returns {2017: 260, 2018: 261, 2019: 261, 2020: 262, 2021: 261, 2022: 260} */
```
## year

```js
wd(date).year
/* shortcut */
wd(date).y
```

```js
let a = wd("2010-04-15");
a.year = 2020;
a.year;       /* return 2020 */
a.toString(); /* return "2020-04-15" */
```
