# Form Elements

Below are the rules for submitting forms using the library tools.

## Name and Value

In order for the form field content to be sent using the library tools, it must have a valid name and value.

The form field name can only contain **alphanumeric characters, dashes and underscores**.

Prevalently, the form field name will be defined by the HTML attribute `name`. If invalid or absent, in a secondary way, the HTML attribute `id` will be used.

As for the value, if invalid, the request will not occur. If an option field (`select`, `radio`, `checkbox`) is not defined, the request will occur but the contents of the field will not be sent.

## Types

The form elements that are able to be sent as data packets in requests are:

|Type|Format|Blank|Sent|Validator|
|:--:|:----:|:---:|:--:|:-------:|
|checkbox|Default|No|Default|No|
|color|Default|Yes|Default|No|
|datetime-local|[Date-Time Note](#date-time-note)|Yes|YYYY-MM-DD**T**HH:MM:SS|Yes|
|datetime|[Date-Time Note](#date-time-note)|Yes|YYYY-MM-DD**T**HH:MM:SS|Yes|
|date|[Date-Time Note](#date-time-note)|Yes|YYYY-MM-DD|Yes|
|email|Default|Yes|Default (comma separated)|Yes|
|file|[File-Select Note](#file-select-note)|Yes|[File-Select Note](#file-select-note)|No|
|hidden|Default|Yes|Default|No|
|month|[Date-Time Note](#date-time-note)|Yes|YYYY-MM|Yes|
|number|Number|Yes|Number (String)|Yes|
|password|Default|Yes|Default|No|
|radio|Default|No|Default|No|
|range|Number|Yes|Number (String)|Yes|
|search|Default|Yes|Default|No|
|tel|Default|Yes|Default|No|
|text|Default|Yes|Default|No|
|time|[Date-Time Note](#date-time-note)|Yes|HH:MM:SS|Yes|
|url|Default|Yes|Default|No|
|week|[Date-Time Note](#date-time-note)|Yes|YYYY-Www|Yes|
|select|[File-Select Note](#file-select-note)|No|[File-Select Note](#file-select-note)|Yes|
|textarea|Default|Yes|Default|No|

- The **Format** column indicates which formats are accepted by the library for the respective form type. The value _Default_ indicates that the behavior is the same as the browser's default.
- The **Blank** column indicates whether the data will be sent when the data is blank or not selected.
- The **Sent** column indicates the format of the data that will be submitted in the request, if valid. The _Default_ value indicates that the behavior is the same as the browser's default (obtained by the _value_ attribute).
- The **Validator** column indicates whether the library does any verification of the value in order to invalidate it and not allow submission.

See [Definitions](Definitions#date-and-time) and [https://w3c.github.io/html-reference/datatypes.html](https://w3c.github.io/html-reference/datatypes.html) (_Accessed on 2022-04-20_).

### Date-Time Note

The following formats are supported for data verification purposes for date and time form elements:

- **datetime-local** and **datetime**: The value must start with a library-recognized date separated by a space or the letter _T_ followed by a library-recognized time format (see date and time).
- **date**: Any date value recognized by the library (see [WD JS Date Tools](WD-JS-Date-Tools)).
- **time**: Any time value recognized by the library (see [WD JS Time Tools](WD-JS-Time-Tools)).
- **month**: Accepted formats are _YYYY-MM_, _MM/YYYY_ and _MM.YYYY_.
- **week**: Accepted formats are _YYYY-Www_ and _ww, YYYY_.

See [WD ATTR Mask Tool](WD-ATTR-Mask-Tool).

### File-Select Note

Submission of the _select_ and _file_ form types by the library is different from the standard submission.

Considering that such forms allow the submission of multiple options or files, as the case may be, the data packet identifier (see [Name and Value](#name-and-value)), when not empty, will follow the following rules:

- if only one file or option, as the case may be, is selected, the data package will be identified by the name of the form element (`name=optionA`).
- if there are multiple files or options, as the case may be, the data package will be identified in the same number of options or selected files. For this, the identifier will be the name of the form element followed by an unscore and an integer that will represent the sequence of the selection starting from zero (`name_0=optionA&name_1=optionB&...`).
