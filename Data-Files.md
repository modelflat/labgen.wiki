Data files can contain tables' and plots' definitions.

## Table variable definition

Syntax:
```
^^<name>[\<human readable name>]
[metainfo strings...]&
^^
[<table contents>...]
```

* Parameters

_name_ - identifier of this table object. can contain unicode letters and _underscores

_human readable name_ - variable meta name, can contain any character except for newline

_table contents_ - contents of the table in form of row and cols. ! An empty line is treated as end of the table

* Metadata

cols=value1; value2;... - specifies column names for table, separated with `;`

## Plot variable definition

Syntax:
```
$$<name>[\<human readable name>]
[metainfo strings...]
$$
```

* Parameters

name / human readable name - same as in table definition.

* Metadata

_axes_= value1; value2 - axes names, default to "x" and "y"

_xrange_= value1; value2 - range for plotting x, defaults to auto-scale

_yrange_= value1; value2 - range for plotting y, defaults to auto-scale

_curve_= name - adds new curve with given name.

### Curve object
Curve objects represent curves on plot. There can be multiple curve objects for plot.
Each curve configured with subsequent lines starting with "."

* Curve configuration

_.color_= value , defaults to black

_.style_= value , defaults to lines with points (_pyplot_'s `marker="o", linestyle="-"`)

_.x_= Python ASTEVAL expression - a single statement, interpreted as lambda function to transform input data for x coordinate

_.y_= Python ASTEVAL expression - a single statement, interpreted as lambda function to transform input data for y coordinate

_.scope_= Python ASTEVAL expression - one or more statements, which are executed just before the computation of y and x occurs.

* Writing expressions for plotting data

Each table parsed from set of data files can be referenced by its name. Inside an interpreter, tables are represented as simple numpy arrays.
Example:
```
.x = log( table1[0] )
.y = log( table2[1] )**2
```
Here _x_ coordinate will consist of logarithm of the first row of table with name `table1`, and _y_ coordinate, in its turn, will be a squared logarithm of the second row of table `table2` 

All functions of Python's `math` and `numpy` modules are available inside the interpreter.
For more information on `asteval`, head on [its site](https://newville.github.io/asteval/).