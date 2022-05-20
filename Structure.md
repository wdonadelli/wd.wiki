# Structure

In this section, the structure of the entire library is presented, containing the description of all its tools.

For additional information, access the link related to each tool.

## JS Static Methods and Attributes

|Name|Returns|Type|Description|
|:--:|:-----:|:--:|:----------|
|[device](WD-JavaScript-Tools#device)|String|Getter|Returns the device type according to the screen size.|
|[lang](WD-JavaScript-Tools#lang)|String|Getter|Returns the language defined on the page or by the browser ([ISO 3166](https://www.iso.org/iso-3166-country-codes.html) [ISO 639](https://www.iso.org/iso-639-language-codes.html)).|
|[now](WD-JavaScript-Tools#now)|Object|Getter|Returns an object of type [time](WD-JS-Time-Tools) whose value is the current time.|
|[today](WD-JavaScript-Tools#today)|Object|Getter|Returns an object of type [date](WD-JS-Date-Tools) whose value is the current date.|
|[url](WD-JavaScript-Tools#url)|String/Null|Function|Returns URL information.|
|[version](WD-JavaScript-Tools#version)|String|Getter|Returns the library version identifier.|
|[$](WD-JavaScript-Tools#query-selector)|Object|Function|Returns an object of type [DOM](WD-JS-DOM-Tools) referencing an HTML element identified by a CSS selector.|
|[$$](WD-JavaScript-Tools#query-selector-all)|Object|Function|Returns an object of type [DOM](WD-JS-DOM-Tools) referencing a set of HTML elements identified by a CSS selector.|

## JS Shared Methods and Attributes

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:----------|
|[finite](WD-JavaScript-Tools#finite)|Boolean|Getter|Returns `true` if the argument is a number other than infinity, otherwise `false`.|
|[notify](WD-JavaScript-Tools#notify)|null|Function|Issues a notification in the browser.|
|[send](WD-JavaScript-Tools#send)|Boolean|Function|Tool to execute web requests.|
|[signal](WD-JavaScript-Tools#signal)|null|Function|Emits a temporary message on the screen.|
|[toString](WD-JavaScript-Tools#tostring)|String|Function|Returns the textual representation of the element.|
|[type](WD-JavaScript-Tools#type)|String|Getter|Returns the nature of the value (see [Types](Types#type)).|
|[valueOf](WD-JavaScript-Tools#valueof)|Number|Function|Returns the numeric representation of the element.|

