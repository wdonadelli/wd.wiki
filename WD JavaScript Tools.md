# WD JavaScript Tools

Este módulo de biblioteca consiste em um conjunto de ferramentas JavaScript implementadas através de métodos e atributos que, dependendo da natureza do elemento, retornam um determinado objeto com atributos e métodos específicos.

O conjunto de ferramentas é chamado pela função `wd`, uma constante. Essa função recebe um argumento que definirá o objeto a ser retornado e as respectivas ferramentas vinculantes. Sua sintax é a seguinte:

```js
wd(value)
```

## Element Types

The generic attribute `type` returns the nature of the element given in the argument in string format.

The argument, depending on its nature, can be informed in the standard JavaScript format or in the form of a String with certain characteristics. Whitespace, in the case of Strings, at the beginning and at the end <u>will be ignored</u>.

Below is a table informing the existing types:

|Description|Type|Example|
|:----------|:--:|:-----:|
|JavaScript null value|null||
|Empty string|null|`""`|
|String with blank characters|null|`"   "`|
|JavaScript undefined value|undefined||
|Javascript boolean value|boolean||
|Javascript Boolean object|boolean||
|JavaScript instance of HTMLElement object|dom||
|JavaScript instance of SVGElement object|dom||
|JavaScript instance of NodeList object|dom||
|JavaScript instance of HTMLCollection object|dom||
|JavaScript instance of HTMLAllCollection object|dom||
|JavaScript instance of HTMLOptionsCollection object|dom||
|JavaScript instance of HTMLFormControlsCollection object|dom||
|Javascript functions|function||
|Javascript Function object|function||
|Javascript RegExp object|regexp||
|Javascript Array object|array||
|Javascript Object object|object||
|Javascript Date object|date||
|String in date format: DD/MM/YYYY|date|`"15/04/2010"`|
|String in date format: MM.DD.YYYY|date|`"04.15.2010"`|
|String in date format: YYYY-MM-DD|date|`"2010-04-15"`|
|String in time format: HH:MM AMPM|time|`"9:45pm"`, `"09:45 AM"`|
|String in time format: HH:MM:SS|time|`"9:45"`, `"09:45"`, `"24:45:00"`, `"00:45"`|
|Javascript number value, except NaN|number||
|Javascript Number object, except NaN;|number||
|String in number format, except NaN and Infinity|number|`"1"`, `"-3e10"`, `".45"`|
|String in factorial format|number|`"1!"`, `"3!"`|
|String in percentage format|number|`"-4.56%"`, `"3.4e-2%"`|
|Javascript string value that doesn't fit into other types.|text||
|Javascript String object that doesn't fit into other types.|text||
|Types not previously specified|unknown||





























The returned object has seven specific categories and a generic category whose attributes and methods are shared with the others. These categories are divided as follows:

- [WD JS Shared Tools](WD-JS-Shared-Tools)
- [WD JS Array Tools](WD-JS-Array-Tools)
- [WD JS Date Tools](WD-JS-Date-Tools)
- [WD JS DOM Tools](WD-JS-DOM-Tools)
- [WD JS Number Tools](WD-JS-Number-Tools)
- [WD JS RegExp Tools](WD-JS-RegExp-Tools)
- [WD JS Text Tools](WD-JS-Text-Tools)
- [WD JS Time Tools](WD-JS-Time-Tools)
