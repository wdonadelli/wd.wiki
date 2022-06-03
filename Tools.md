# Tools: Methods and Attributes

In this section, the structure of the entire library is presented, containing the description of all its tools.

For additional information, access the link related to each tool.

## Array

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:---------|
|[add](WD-JS-Array-Tools#add)|Array|Function|Append items to the array.|
|[cell](WD-JS-Array-Tools#cell)|Array|Function|Gets a list of values contained in a matrix from their addresses.|
|[check](WD-JS-Array-Tools#check)|Boolean|Function|Checks if all values provided as an argument are present in the array.|
|[count](WD-JS-Array-Tools#count)|Integer|Function|Indicates the number of times a value appears in the array.|
|[data](WD-JS-Array-Tools#data)|Object|Function|Displays statistical data about the values contained in the matrix.|
|[del](WD-JS-Array-Tools#del)|Array|Function|Remove items from array.|
|[item](WD-JS-Array-Tools#item)|Integer|Function|Returns the specified item or array length.|
|[rpl](#WD-JS-Array-Toolsrpl)|Array|Function|Replaces items in the array.|
|[search](#WD-JS-Array-Toolssearch)|Array|Function|Finds the indices of the entered value.|
|[sort](WD-JS-Array-Tools#sort)|Array|Getter|Returns the sorted array (ascending order).|
|[tgl](WD-JS-Array-Tools#tgl)|Array|Function|Toggles the existence of items in the array.|
|[unique](WD-JS-Array-Tools#unique)|Array|Getter|Returns the array with no repeated values.|

## Shared

|Name|Returns|Type|Descrition|
|:--:|:-----:|:--:|:----------|
|[finite](WD-JavaScript-Tools#finite)|Boolean|Getter|Returns `true` if the argument is a number other than infinity, otherwise `false`.|
|[notify](WD-JavaScript-Tools#notify)|null|Function|Issues a notification in the browser.|
|[send](WD-JavaScript-Tools#send)|Boolean|Function|Tool to execute web requests.|
|[signal](WD-JavaScript-Tools#signal)|null|Function|Emits a temporary message on the screen.|
|[toString](WD-JavaScript-Tools#tostring)|String|Function|Returns the textual representation of the element.|
|[type](WD-JavaScript-Tools#type)|String|Getter|Returns the nature of the value (see [Types](Types#type)).|
|[valueOf](WD-JavaScript-Tools#valueof)|Number|Function|Returns the numeric representation of the element.|

## Static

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


