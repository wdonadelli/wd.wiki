# WD JS Date Tools

The time zone effects are disregarded and the value od the `input` argument take the following forms:
    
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

## Attributes

|Name|JS Type|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|`day`|Number (integer)|Setter/Getter|Get/Set the day value (1-31).|
|`d`|Number (integer)|Setter/Getter|Shortcut to `day`.|
|`month`|Number (integer)|Setter/Getter|Get/Set the month value (1-12).|
|`m`|Number (integer)|Setter/Getter|Shortcut to `month`.|
|`year`|Number (integer)|Setter/Getter|Get/Set the year value (1-9999).|
|`y`|Number (integer)|Setter/Getter|Shortcut to `year`.|
|`length`|Number (integer)|Getter|Returns the number of days in the year (365/366).|
|`shortMonth`|String|Getter|Returns the textual abbreviation of the month.|
|`longMonth`|String|Getter|Returns the textual value of the month.|
|`shortDay`|String|Getter|Returns the textual abbreviation of the day of the week.|
|`longDay`|String|Getter|Returns the textual value of the day of the week.|
|`today`|Number (integer)|Getter|Returns the numeric value of the day of the week, from Sunday to Saturday (1-7).|
|`size`|Number (integer)|Getter|Returns the number of days in the month.|
|`workingYear`|Number (integer)|Getter|Returns the total number of working days in the year (without Saturdays and Sundays).|
|`working`|Number (integer)|Getter|Returns the number of working days until the date entered.|
|`days`|Number (integer)|Getter|Returns the number of days until the given date.|
|`week`|Number (integer)|Getter|Returns the week number of the given date.|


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

## format

```js
wd(date).format(str)
```



It is a method that returns the data of the preformatted object.





`string`: (optional) If not defined, will return the same object result with the toString method. The argument consists of a string where you can enter attributes of the object as format below:

- %d numerical value of the day.
- %D numerical value of the day (two digits).
- @d day of year.
- %m numerical value of the month.
- %M numerical value of the month (two digits).
- @m number of days in month.
- #m short name of the month.
- #M long name of the month.
- %y numerical value of year.
- %Y numerical value of year (four-digit).
- %w numerical value of day of week.
- @w numerical value of week of year.
- #w short name of the day of week.
- #W long name of the day of week.
- %l days in the year.
- %c days remaining for the end of the year.
- %b Business days in the year until the specified date.
- %B Business days in the year.

`locale`: (optional) Consists of a string representing the location (e.g. "pt-BR"). If not set, the location will be the one entered in the lang attribute of the html tag, the provided browser value or "en-US".

### longMonth

It is a method that returns the long name of the month.

```js
longMonth(locale)
```

`locale`: The definition of locale is the same as the [format](#format) method.

### longWeek

It is a method that returns the long name of the day of week.

```js
longWeek(locale)
```

`locale`: The definition of locale is the same as the [format](#format) method.

### shortMonth

It is a method that gets the short name of the month.

```js
shortMonth(locale)
```

`locale`: The definition of locale is the same as the [format](#format) method.

### shortWeek

It is a method that returns the short name of the day of week.

```js
shortWeek(locale)
```

`locale`: The definition of locale is the same as the [format](#format) method.

### toString

returns the date in "YYYY-MM-DD" format.

```js
toString()
```

### valueOf

Returns the number of days elapsed from 0001-01-01 (day 1) until day 9999-12-31 (last day), based on the projection of the Gregorian calendar. If the date limit is exceeded, the date will be set at the respective limit.

```js
valueOf()
```
