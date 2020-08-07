# WD CSS Components

Component styles are generally applied to containers, changing the behavior of the element or its children. The behavior is defined based on class attributes.

## Code

Defines a space for writing computational coding. The highlights of the code are stylized using the HTML elements `cite`,` em`, `kbd`,` q`, `samp` and` var`.

### Parent Element

- `wd-code`: Defines an element for defining the code.

### Child Elements

- `cite`: The HTML tag defines formatting for comments.
- `em`: The HTML tag defines formatting to emphasize reserved words in the code.
- `kbd`: The HTML tag defines formatting HTML tags.
- `q`: The HTML tag defines formatting for strings.
- `samp`: The HTML tag defines formatting for returns.
- `var`: The HTML tag define formatting for values.


## Columns

These are buildings of horizontally aligned blocks.

### Parent Element

- `wd-row`: defines the parent container that will group the columns.

### Child Elements

- `wd-col-??`: defines the child container that will have the column behavior.

The characters `??` define the column size. The size is represented by an integer from 01 to 12 (two digits) that indicate the number of spaces occupied among 12 available.

### Ancestral element

- `wd-col-center-??`: Centers the text of the indicated column.
- `wd-col-right-??`: Align the text of the indicated column to the right.
- `wd-col-left-??`: Left align the text of the indicated column.
- `wd-col-blue-??`: Sets blue as the font color of the indicated column
- `wd-col-red-??`: Defines red as the font color of the indicated column
- `wd-col-green-??`: Sets green as the font color of the indicated column
- `wd-col-mark-??`: Highlights the column of the indicated column

The class attributes above must be placed in an element immediately ancestral to the container that has the class attribute `wd-row`, whose objective will be to group the rows of the columns, similar to the function of the element `tbody` of the `table` element. The attributes can even be used in the element `thead`, `tbody` and `tfoot` to organize the columns of the table, observing the limit of 12 columns only.

The characters `??` indicate the column to have the behavior applied. The column is indicated by an integer from 01 to 12 (two digits) that represents its position in relation to the parent container, that is, "01" represents the first child, "02" the second child and so on.

