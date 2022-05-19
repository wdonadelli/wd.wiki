# Form Elements

## Name and Value

In order for the form field content to be sent using the library tools, it must have a valid name and value.

The form field name can only contain **alphanumeric characters, dashes and underscores**.

Prevalently, the form field name will be defined by the HTML attribute `name`. If invalid or absent, in a secondary way, the HTML attribute `id` will be used.

As for the value, if invalid, the request will not occur. If an option field (`select`, `radio`, `checkbox`) is not defined, the request will occur but the contents of the field will not be sent.

## Types

The form elements that are able to be sent as data packets in requests are:

|Tag|Type|Format|Sent blank|
|:-:|:--:|:----:|:--------:|
|input|checkbox||No|
|input|color||Yes|
|input|datetime-local|_YYYY-MM-DD_**T**_HH:MM:SS_|Yes|
|input|datetime|_YYYY-MM-DD_**T**_HH:MM:SS_|Yes|
|input|date|_YYYY-MM-DD_|Yes|
|input|email||Yes|
|input|file||No|
|input|hidden||Yes|
|input|month|_YYYY-MM_|Yes|
|input|number||Yes|
|input|password||Yes|
|input|radio||No|
|input|range||Yes|
|input|search||Yes|
|input|tel||Yes|
|input|text||Yes|
|input|time|_HH:MM:SS_|Yes|
|input|url||Yes|
|input|week|_YYYY_**-W**_ww_|Yes|
|select|||No|
|textarea|||Yes|

_WW_ represents the week number from _01_ to _53_ (See [JS Time Tools](WD-JS-Time-Tools), [JS Date Tools](WD-JS-Date-Tools) and [https://w3c.github.io/html-reference/datatypes.html](https://w3c.github.io/html-reference/datatypes.html) _Accessed on 2022-04-20_).

The behavior of the `select` and `file` (`input`) forms is different from the standard submission.

Considering that such forms allow the submission of multiple options or files, as the case may be, the identifier of the data package (attribute _name_ or _id_ of the form, see below) will be in the amount of information collected plus an index that represents its sequence in the format `name_#`, where _#_ is the index starting at zero. This criterion is adopted even if only one information is collected.

#### The Data Packet Identifier

During the request, the information contained in a form is sent through an identifier. By default, the identifier is defined by the `name` attribute.

The _send_ method also uses this identifier to send data packets. However, in a secondary way, if the attribute has not been defined, the method will use the value of the `id` attribute for this purpose. If neither of the two attributes have been informed, the form field will not participate in the request.

