# WD JS Time Tools

The time zone effects are disregarded and the value of the argument take the following forms:

- HH:MM
- HH:MM:SS
- H:MM AMPM

The textual representation of time must be a valid value, otherwise it will not be treated as a date and a different object will be returned.

The initial value can be modified by attributes.

To find the description of the tools presented in this section, it is recommended that you read the following topics:

- [Definitions: Date and Time](Definitions#date-and-time)
- [Tools: Time](Tools#time)
- [Types](Types)

## format

```js
wd(time).format(str)
```

|Argument|Type|Mandatory|Description|
|:------:|:--:|:-------:|:----------|
|`str`|String|Yes|String containing the encoding to be displayed.|


The argument consists of a string where an encoding will be inserted to display the object's data, building personalized information. Encoding are shortcuts for object attributes as below:

|Code|Attribute|
|:--:|:-------:|
|`%h`|`hour`|
|`%H`|`hour` (two digits)|
|`#h`|`h12`|
|`%m`|`minute`|
|`%M`|`minute` (two digits)|
|`%s`|`second`|
|`%S`|`second` (two digits)|

```js
let a = wd("9:04:45");
a.format("%Hh%M");
/* Returns "09h04" */
```

## h12


```js
wd(time).h12
```

```js
let a = wd("22:10");
a.h12;         /* returns "10:10 PM" */
```

## hour

```js
wd(time).dour
/* shortcut */
wd(time).h
```

```js
let a = wd("22:10");
a.hour = 10;
a.hour;       /* returns 10 */
a.toString(); /* returns "10:10:00" */
a.hour = 24;
a.hour;       /* returns 0 */
a.toString(); /* returns "00:10:00" */
a.hour = 25;
a.hour;       /* returns 1 */
a.toString(); /* returns "01:10:00" */

let b = wd("12:00:00");
b.hour = -1;
b.hour;       /* returns 59 */
b.toString(); /* returns "23:00:00" */
```

## minute

```js
wd(time).minute
/* shortcut */
wd(time).m
```

```js
let a = wd("22:10");
a.minute = 20;
a.minute;     /* returns 20 */
a.toString(); /* returns "22:20:00" */
a.minute = 60;
a.minute;     /* returns 0 */
a.toString(); /* returns "23:00:00" */
a.minute = 61;
a.minute;     /* returns 1 */
a.toString(); /* returns "00:01:00" */

let b = wd("12:00:00");
b.minute = -1;
b.minute;     /* returns 59 */
b.toString(); /* returns "11:59:00" */
```

## second

```js
wd(time).second
/* shortcut */
wd(time).s
```

```js
let a = wd("22:10");
a.second = 20;
a.second;     /* returns 20 */
a.toString(); /* returns "22:10:20" */
a.second = 60;
a.second;     /* returns 0 */
a.toString(); /* returns "22:11:00" */
a.second = 61;
a.second;     /* returns 1 */
a.toString(); /* returns "22:12:01" */
a.second = -119;
a.second;     /* returns 1 */
a.toString(); /* returns "22:12:01" */

let b = wd("12:00:00");
b.second = -1;
b.second;     /* returns 59 */
b.toString(); /* returns "11:59:59" */
```
