# Types

## Type

The table below indicates the types (String) of values worked by the library (see [type](WD-JavaScript-Tools#shared-attributes) attribute and [Definitions](Definitions)):

|Description|Type|
|:----------|:--:|
|Array object|array|
|Boolean object or value|boolean|
|Date object|date|
|Empty String or with non-printable characters|null|
|Function object or value|function|
|HTMLAllCollection object instance|dom|
|HTMLCollection object instance|dom|
|HTMLElement object instance|dom|
|HTMLFormControlsCollection object instance|dom|
|HTMLOptionsCollection object instance|dom|
|NodeList object instance|dom|
|Null value|null|
|Number object or value, except `NaN`|number|
|Object object|object|
|RegExp object|regexp|
|String in [date format](WD-JS-Date-Tools) (_DD/MM/YYYY MM.DD.YYYY YYYY-MM-DD_)|date|
|String in [factorial format](WD-JS-Number-Tools)|number|
|String in number format, except `NaN` and `Infinity`|number|
|String in [percentage format](WD-JS-Number-Tools)|number|
|String in [time format](WD-JS-Time-Tools) (_HH:MM:SS H:MM AMPM_)|time|
|String object or value that doesn't fit into other types|text|
|SVGElement object instance|dom|
|Types not previously specified|unknown|
|Undefined value|undefined|


## Values and Strings

The table below informs the return format, textual and value, for each type of item (see [toString](WD-JavaScript-Tools#tostring) and [valueOf](WD-JavaScript-Tools#valueof) methods).

|Type|Value|valueOf|toString|
|:--:|:---:|:-----:|:------:|
|undefined||`Infinity`|`"?"`|
|null||`0`|`""`|
|boolean|`true`|`1`|`"True"`|
|boolean|`false`|`0`|`"False"`|
|function||default function behavior|default function behavior|
|object||default object behavior|object JSON format|
|text||default string behavior|default string behavior|
|number||default number behavior|default number behavior|
|number|`Infinity`|default number behavior|"&#x002B;&#x221E;"|
|number|`-Infinity`|default number behavior|"&#x2212;&#x221E;"|
|time||`3600*HH + 60*MM + SS`|`"HH:MM:SS"`|
|data||`[Date Object].valueOf() / (24*60*60*1000)`|`"YYYY-MM-DD"`|
|array||array copy|array JSON format|
|dom||a copy of the array with the HTML elements|default array behavior|
|unknown||default behavior|default behavior|
