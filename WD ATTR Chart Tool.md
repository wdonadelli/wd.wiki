# WD ATTR Chart Tool

The reference for how the attribute works is in the following tools:

- [WD JS Tools: send](WD-JavaScript-Tools#send)
- [WD JS DOM Tools: chart](WD-JS-DOM-Tools#chart)
- [data-wd-send](WD-ATTR-Send-Tools)
- [WD JS Text Tools: csv](WD-JS-Text-Tools#attributes)


The tool's target is the element that contains it.

The graph construction can have two different data sources: a HTML table **OR** a CSV file.


In the case of a CSV file, the attribute has the following specific arguments:

|Name|Type|Mandatory|Description|
|:--:|:--:|:-------:|:----------|
|path|String|Yes|Path to the CSV file with the dataset.|
|method|String|No|See [method](WD-JavaScript-Tools#send) argument.|
|$ or $$|CSS|No|Defines the form fields containing the data to be submitted (see [data-wd-send](WD-ATTR-Send-Tools)).|

In the case of an HTML table, the attribute has the following specific arguments:

|Name|Type|Mandatory|Description|
|:--:|:--:|:-------:|:----------|
|$|CSS|Yes|Specifies the HTML table with the data content.|

In both situations, there are the following arguments:

|Name|Type|Mandatory|Description|
|:--:|:--:|:-------:|:----------|
|cols|Integer/String|Yes|Specifies the dataset columns for chart construction and the chart type.|
|labels|String|Yes|Specifies the title and names of the axes.|

The `labels` argument must contain the title of the graph, the name of the X axis and the name of the Y axis, separated by commas, following the aforementioned sequence: _labels{Title,X axis,Y axis}_.

The `cols` argument must contain the order of the columns that will be used to create the graph, separated by commas. At least there will be two columns, the first one representing the reference value (X axis) and the other columns representing the curves that will be plotted (Y axis): _cols{0,1,3,4...}_

The `cols` argument can also be used to inform the type of curve to be plotted (see [type](WD-JS-DOM-Tools#chart) attribute). For this, you must inform the type of curve right after the column number separated by the character `:`: _cols{0,1:lin,3:geo,4:avg...}_.

The table below will be used as an example to clarify the construction of the data set:

|Col0|Col1|Col2|Col3|
|:--:|:--:|:--:|:--:|
|1|3|1|1|
|2|5|4|4|
|3|7|9|10|
|4|9|16|14|
|5|11|25|19|

The column header will define the name of the curve, except for the reference column (X axis), which will not have a name.

To build a CSV file with the same datasets, you can write as follows (see [csv](WD-JS-Text-Tools#attributes) attribute):

```csv
Col0	Col1	Col2	Col3
1	3	1	1
2	5	4	4
3	7	9	10
4	9	16	14
5	11	25	19
```

```html
<table id="data">
	<thead>
		<tr><th>Col0</th><th>Col1</th><th>Col2</th><th>Col3</th></tr>
	</thead>
	<tbody>
		<tr><td>1</td><td>3</td><td>1</td><td>1</td></tr>
		<tr><td>2</td><td>5</td><td>4</td><td>4</td></tr>
		<tr><td>3</td><td>7</td><td>9</td><td>10</td></tr>
		<tr><td>4</td><td>9</td><td>16</td><td>14</td></tr>
		<tr><td>5</td><td>11</td><td>25</td><td>19</td></tr>
	</tbody>
</table>

<!-- Defining the dataset of "Col0" as the X axis and "Col1" as the Y axis: -->
<div data-wd-chart="${#data}cols{0,1}labels{Graphic 1,X,Y}"></div>

<!-- Defining graph with two curves (adding "Col2"): -->
<div data-wd-chart="${#data}cols{0,1,2}labels{Graphic 2,X,Y}"></div>

<!-- Setting curve fit (type) to "Col2": -->
<div data-wd-chart="${#data}cols{0,1,2:geo}labels{Graphic 3,X,Y}"></div>

<!-- Building a comparative chart with the entire set (X axis could be different from numbers): -->
<div data-wd-chart="${#data}cols{0,1:compare,2:compare,3:compare}labels{Graphic 4,X,Y}"></div>

<!-- For example in the case of a CSV file: -->
<div data-wd-chart="path{myFile.csv}cols{0,1}labels{Graphic 1,X,Y}"></div>
```
