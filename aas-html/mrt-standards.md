# MRT Standards

The AAS Journal’s machine-readable tables follow most of the [conventions for ASCII tables](http://vizier.u-strasbg.fr/doc/catstd.htx) developed and used by the [CDS](http://cdsweb.u-strasbg.fr/). Unlike the CDS standard, the AAS tables combine article and data metadata and the data itself into a single file. An example of the article + data metadata is given below.

The data portion of a machine-readable table should contain measurements provided **at precisions consistent with the measurement uncertainties**. If measurements are reproduced from a published catalog then they should be reproduced with 100% fidelity and appropriately referenced either to the ADS bibcode or Vizier catalog identifier. Data dumps provided at the floating-point precision of a computer are inconsistent with these requirements and will be returned to the author for correction, i.e., rounding to significant digits.

The meta-data header provides the key to interpreting the data that follows. Under the section labeled “Byte-by-byte Description of file:” a five column table is used to describe the data. These columns include:

1.  the starting and ending byte locations of the data column separated by a dash.
2.  the format of the data column where:
    - **A***n* represents a character string of width *n*
    - **I***n* represents an integer number of maximum width *n*
    - **F***n*.*m* represents a real number of maximum width *n* and *m* digits after the decimal.
    - **E***n*.*m* represents a real number of maximum width *n* and *m*digits after the decimal
3.  the units of the data column. Most of the common astronomical units have [predefined symbols](/mrt-units/#symbols). Note that the standard is to use SI units. Thus Ångströms are given as 0.1nm and ergs/s/cm² are mW/m². Units are written as a single word with “/” to represent division, “.” to represent multiplication, and “+” and “-” for exponential notation (*e.g.* 10⁻⁷ W/cm² is written as 10-7W/cm2). In cases where the column data is a logarithm, the unit is surrounded by “\[ \]”s. Unitless values are represented by “- – -“.
4.  the label or column header. Some of the most common astronomical values have [predefined labels](/mrt-labels/#checked). These labels are recognized by our software and check for values exceeding certain limits (e.g. if the label Rad is used for radius, any data in the column with values less than 0 will be flagged). Data columns that reference other columns also have [predefined labels](/mrt-labels/#reflab). The most common is “e_label” which is given to the +/- error data of the data referenced by “label”.
5.  the explanation field provides [information about the column data](/mrt-explanation/). If the description is followed by a number surrounded by “( )”s addition information is provided in the “Notes” section which follows this meta-header table. The description can also be preceded by other characters which have special meaning. The two most common are “?” and “\[ \]”. The “?” flag is used to indicate that NULL values are allowed in a numeric (but not a string) column. The values between the brackets are the only allowed values that may appear in the data column. All other values are flagged in the data checking programs.

An example article+data metadata header. The title is the title of the submitted article, not a table specific title. The author list should include all authors on the submitted paper, following the example below. The “Table” field is the table title. The data continues below the last line after any extended comments or references have been inserted.

``` p1
Title: An Interesting Article submitted to the Research Notes of the AAS
Authors: Muench A.A., Schwarz G., Payne-Gaposchkin C., Banneker B., Hubble E.
Table: Radial Velocities of Unbound Interstellar Asteroids
================================================================================
Byte-by-byte Description of file: datafile1.txt
--------------------------------------------------------------------------------
   Bytes Format Units Label  Explanations
--------------------------------------------------------------------------------
   1-  8 F8.3   d       BJD      Barycentric Julian date, BJD-2454900, days
  10- 15 F6.2   m/s     RV       Radial Velocity (1)
  17- 20 F4.2   m/s   e_RV       1-sigma RV Uncertainty
  22- 26 F5.3   ---     SHK      S-value Activity Indicator
--------------------------------------------------------------------------------
Note (1): Barycentric Radial velocity; see Lindegren & Dravins (2003A&A...401.1185L)
--------------------------------------------------------------------------------
 456.789  -1.11 3.33 0.777
... data continues ...
```

[](https://journals.aas.org/professional-and-ethical-standards-for-the-aas-journals/)

