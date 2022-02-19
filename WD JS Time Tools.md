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

## Attributes

|Name|JS Type|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|`hour`|Integer ¹|Setter/Getter|Get/Set the hour value (0-23).|
|`h`|Integer ¹|Setter/Getter|Shortcut to `hour`.|
|`minute`|Integer¹|Setter/Getter|Get/set minutes value (0-59).|
|`m`|Integer ¹|Setter/Getter|Shortcut to `minute`.|
|`second`|Integer ¹|Setter/Getter|Get/set seconds value (0-59).|
|`s`|Integer ¹|Setter/Getter|Shortcut to `second`.|
|`h12`|String|Getter|Returns the time in 12-hour format.|

<p>¹ <span style="font-size: smaller">Number</span></p>


```js
let a = wd("22:10");
a.minute = 59;
a.minute;      /* return 59 */
a.h12;         /* return 10:59 PM */
a.minute = 60;
a.minute;      /* return 0 */
a.h12();       /* return 11:00 PM */
a.hour = 24;
a.hour;        /* return 0 */
```

## format

```js
wd(time).format(str)
```

Returns the object's data according to the encoding given in the argument.

|Argument|JS Type|Mandatory|Description|
|:------:|:-----:|:-------:|:----------|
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
