# Form Elements

Below are the rules for submitting forms using the library tools.

## Name and Value

In order for the form field content to be sent using the library tools, it must have a valid name and value.

The form field name can only contain **alphanumeric characters**, **dashes** and **underscores**.

Prevalently, the form field name will be defined by the HTML attribute `name`. If invalid or absent, in a secondary way, the HTML attribute `id` will be used.

As for the value, if invalid, the request will not occur. If an option field (`select`, `radio`, `checkbox`) is not defined, the request will occur but the contents of the field will not be sent.

## Types

The form elements that are able to be sent as data packets in requests are:

|Type|Format|Blank|Sent|Validator|
|:--:|:----:|:---:|:--:|:-------:|
|checkbox|Any|No|Default|No|
|color|Any|Yes|Default|No|
|datetime-local|[Date-Time](#date-time)|Yes|YYYY-MM-DD**T**HH:MM:SS|Yes|
|datetime|[Date-Time](#date-time)|Yes|YYYY-MM-DD**T**HH:MM:SS|Yes|
|date|[Date-Time](#date-time)|Yes|YYYY-MM-DD|Yes|
|email|Any|Yes|[Multiple](#multiple)|Yes|
|file|Any|Yes|[File](#file)|No|
|hidden|Any|Yes|String|No|
|month|[Date-Time](#date-time)|Yes|YYYY-MM|Yes|
|number|Number|Yes|Number (String)|Yes|
|password|Any|Yes|Default|No|
|radio|Any|No|DefaultNo|
|range|Number|Yes|Number (String)|Yes|
|search|Any|Yes|Default|No|
|tel|Any|Yes|Default|No|
|text|Any|Yes|Default|No|
|time|[Date-Time](#date-time)|Yes|HH:MM:SS|Yes|
|url|Any|Yes|Default|Yes|
|week|[Date-Time](#date-time)|Yes|YYYY-Www|Yes|
|select|Any|Yes|[Multiple](#multiple)|No|
|textarea|Any|Yes|Default|No|

- The **Format** column indicates which formats are accepted by the library for the respective form type, if no value is specified, it will obey browser rules.
- The **Blank** column indicates whether the data will be sent when the data is blank or not selected.
- The **Sent** column indicates the format of the data that will be submitted in the request, if valid. The _Default_ value indicates that the information sent is that obtained by the _value_ attribute.
- The **Validator** column indicates whether the library does any verification of the value in order to invalidate it and not allow submission. If there is a validator in the request, the submitted value may have its appropriate format, without prejudice to its validity, to be sent.

<!-- [https://w3c.github.io/html-reference/datatypes.html](https://w3c.github.io/html-reference/datatypes.html) (_Accessed on 2022-04-20_). -->

When the browser has a built-in field validator, the accepted values will be those defined by the browser.

Spaces at the ends are ignored.

### Date-Time

The following formats are supported for data verification purposes for date and time form elements:

- **datetime-local** and **datetime**: The value must start with a library-recognized date separated by a space or the letter _T_ followed by a library-recognized time format (see date and time).
- **date**: Any date value recognized by the library (see [WD JS Date Tools](WD-JS-Date-Tools)).
- **time**: Any time value recognized by the library (see [WD JS Time Tools](WD-JS-Time-Tools)).
- **month**: Accepted formats are _YYYY-MM_, _MM/YYYY_ and _MM.YYYY_.
- **week**: Accepted formats are _YYYY-Www_ and _ww, YYYY_ (comma followed by a blank space.).

See [WD ATTR Mask Tool](WD-ATTR-Mask-Tool).

### Multiple

The information from multiple possibilities fields (_select_, _email_) is sent as a string whose items/options are **separated by commas**. If there is no information to send, the string will be empty.

Commas are only used to separate multiple email addresses. In other cases, commas will be considered invalid (_email_) or ignored (_select_).

### File

File field submission occurs differently.

The form identifier (see [Name and Value](#name-and-value)) will register the number of files informed in the respective field (an integer). The data packet containing the information of each file will be sent individually and its identifier in the submission will be the field identifier followed by an underscore and an integer (from zero) that will represent the selection sequence.

For example, if the form field name is _myFiles_ and three files (_A_, _B_ and _C_) are selected for submission, the identifier **myFiles** will contain the value _3_ (number of files), **myFiles_0** will contain the data package from _file A_, **myFiles_1** the data package from _file B_, and **myFiles_2** the data package from _file C_.

If no file is selected for submission, the identifier **myFiles** would have the value _0_ and no data packets (identifiers **myFile_#**) would be sent in the request.

If the request is with the _GET_ method, the logic will be the same, however the data package of each file will contain a **JSON object** containing information about the files (name, type, size and lastModified), if available by the browser. Example: `myFile_0={"name":"A","type":"text/plain","size":62,"lastModified":1589487780000}`.


