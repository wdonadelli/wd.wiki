# WD JS Date Tools

The time zone effects are disregarded and the value of the argument take the following forms:
    
- `"YYYY-MM-DD"`
- `"MM.DD.YYYY"`
- `"DD/MM/YYYY"`
- JavaScript Date Object

The values have the following definitions:

|Code|Description|
|:--:|:----------|
|`"YYYY"`|Four-digit year (integer from 0001 to 9999).|
|`"MM"`|Month with two digits (integer from 01 to 12).|
|`"DD"`|Day with two digits (integer from 01 to 31). |

The textual representation of the date must be a valid date, otherwise it will not be treated as a date and a different object will be returned.

### Definitions

|Value|Description|
|:---:|:----------|
|Number¹|Integer.|

## Attributes

The initial value can be modified by attributes.

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|`day`|Number¹|Setter/Getter|Get/Set the day value (1-31).|
|`d`|Number¹|Setter/Getter|Shortcut to `day`.|
|`month`|Number¹|Setter/Getter|Get/Set the month value (1-12).|
|`m`|Number¹|Setter/Getter|Shortcut to `month`.|
|`year`|Number¹|Setter/Getter|Get/Set the year value (1-9999).|
|`y`|Number¹|Setter/Getter|Shortcut to `year`.|
|`length`|Number¹|Getter|Returns the number of days in the year (365/366).|
|`shortMonth`|String|Getter|Returns the textual abbreviation of the month.|
|`longMonth`|String|Getter|Returns the textual value of the month.|
|`shortDay`|String|Getter|Returns the textual abbreviation of the day of the week.|
|`longDay`|String|Getter|Returns the textual value of the day of the week.|
|`today`|Number¹|Getter|Returns the numeric value of the day of the week, from Sunday to Saturday (1-7).|
|`size`|Number¹|Getter|Returns the number of days in the month.|
|`workingYear`|Number¹|Getter|Returns the total number of working days in the year (without Saturdays and Sundays).|
|`working`|Number¹|Getter|Returns the number of working days until the date entered.|
|`days`|Number¹|Getter|Returns the number of days until the given date.|
|`week`|Number¹|Getter|Returns the week number of the given date.|

The reference for the return of attributes `shortMonth`, `longMonth`, `shortDay` and `longDay` is the location defined by [`wd.lang`](WD-JavaScript-Tools#wd-static-methods-and-properties).

```js
let a = wd("15/04/2010");
a.day = 30;
a.day;        /* return 30 */
a.toString(); /* return 2010-04-30 */
a.day = 31;
a.day;        /* return 1 */
a.toString(); /* return 2010-05-01 */
```

## Methods

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|[format](#format)|String|Function|Returns custom information.|

### format

```js
wd(date).format(str)
```

Returns the object's data according to the encoding given in the argument.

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
