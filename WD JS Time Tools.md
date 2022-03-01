# WD JS Time Tools

The time zone effects are disregarded and the value of the argument take the following forms:

- `"HH:MM:SS"`
- `"H:MM AMPM"`

The values have the following definitions:

|Code|Description|
|:--:|:----------|
|`"HH"`|Hour with one or two digits (integer from 0 to 24).|
|`"H"`|12h clock with one or two digits (integer from 1 to 12).|
|`"MM"`|Minutes with two digits (integer from 00 to 59).|
|`"SS"`|Seconds with two digits (integer from 00 to 59) (Optional).|
|`"AMPM"`|_Ante Meridiem_ or _Post Meridiem_ (case insensitive and with optional white space)|

The textual representation of time must be a valid value, otherwise it will not be treated as a date and a different object will be returned.

### Definitions

|Value|Description|
|:---:|:----------|
|Number¹|Integer.|

## Attributes

The initial value can be modified by attributes.

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|`hour`|Number¹|Setter/Getter|Get/Set the hour value (0-23).|
|`h`|Number¹|Setter/Getter|Shortcut to `hour`.|
|`minute`|Integer¹|Setter/Getter|Get/set minutes value (0-59).|
|`m`|Number¹|Setter/Getter|Shortcut to `minute`.|
|`second`|Number¹|Setter/Getter|Get/set seconds value (0-59).|
|`s`|Number¹|Setter/Getter|Shortcut to `second`.|
|`h12`|String|Getter|Returns the time in 12-hour format.|


```js
let a = wd("22:10");
a.valueOf();   /* returns 79800 */
a.minute = 59;
a.minute;      /* returns 59 */
a.h12;         /* returns 10:59 PM */
a.minute = 60;
a.minute;      /* returns 0 */
a.h12;         /* returns 11:00 PM */
a.hour = 24;
a.hour;        /* returns 0 */
a.toString();  /* returns 00:00:00 */
a.valueOf();   /* returns 0 */
```

## Methods

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|[format](#format)|String|Function|Returns custom information.|

### format

```js
wd(time).format(str)
```

Returns the object's data according to the encoding given in the argument.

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
