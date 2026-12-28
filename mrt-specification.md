# AAS Machine-Readable Table (MRT) Format Specification

**Status:** Draft 3, 2026-12-28. Derived from the published AAS standard, refined and made concrete by the behavior of the astropy reader and writer and by the decisions recorded in astropy PRs \#20646, \#20723, \#20740, \#20827 and \#21176 and issues \#18389, \#18390 and \#17840.

**Precedence.** Where the published standard is silent or ambiguous, this document follows the astropy implementation (`astropy/io/ascii/mrt.py` and `cds.py`) as the arbiter. The exceptions are the defects listed in §13, which are known and scheduled to be fixed; for those, this document specifies the intended behavior, not the current one. Statements about astropy are marked **\[astropy\]**; unmarked statements are the format itself.

**Conformance language.** MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used in the RFC 2119 sense.

---

## 1\. Scope

An MRT file is the form in which tabular data is submitted to and published by the AAS Journals. It is a single plain-text file containing a short metadata header, a column-by-column description of a fixed-width data layout, optional notes, and the data itself.

MRT is a publication format, not a storage format. The AAS data editors' position (\#20646) is that an MRT file should be very close to publishable as written. Tables intended for internal use should use ECSV or FITS.

MRT descends from the CDS catalogue standard; the two are compared in §11. Nothing in §2–§10 depends on that standard.

### 1.1 Sources

- AAS: [https\://journals.aas.org/mrt-overview/](https://journals.aas.org/mrt-overview/), `/mrt-standards/`, `/mrt-explanation/`, `/mrt-labels/`, `/mrt-units/`.  
- CDS: *Standards for Astronomical Catalogues v2.0*, §3.1–3.6, consulted for rules that the AAS pages inherit but do not restate. The original URL (`vizier.u-strasbg.fr/doc/catstd.htx`) is dead; a live mirror is [https\://vizier.cfa.harvard.edu/vizier/doc/catstd.htx](https://vizier.cfa.harvard.edu/vizier/doc/catstd.htx).  
- astropy `astropy/io/ascii/mrt.py`, `cds.py`, `tests/test_cds.py`, `docs/io/ascii/write.rst`.  
- Clarifications by the AAS data editor (@augustfly) in astropy \#20646 and \#20827.

---

## 2\. File-level rules

2.1. The file is plain text. Line ends are `\n`; readers SHOULD accept `\r\n`.

2.2. The character set is ASCII. The standard never says so explicitly, but every construct it defines (Fortran formats, byte positions, the unit and label character rules) assumes one byte per character. Non-ASCII content makes the `Bytes` column meaningless for any reader that counts bytes. **\[astropy\]** The writer does not currently check this (open question, §13.6).

2.3. No line in the metadata part of the file (everything before the data section) may exceed **80 characters**. Data lines are not limited.

2.4. The file is organised in **sections separated by delimiter lines**. A delimiter line consists of a single repeated character, either `-` or `=`, and nothing else. The standard gives no count; every example uses exactly 80, and the 80-character line limit is the only hard upper bound. **\[astropy\]** The reader recognises a delimiter as a left-flushed line that starts with at least six `-` or at least seven `=` and whose non-blank content is a single repeated character; trailing blanks are allowed, leading blanks are not, and there is no upper bound (`cds.py::_is_section_delimiter`). The writer always emits exactly 80 characters.

2.5. The **data section is everything after the last delimiter line** in the file. **\[astropy\]** This is how the reader locates the data. A file whose notes follow the last delimiter cannot be read without the `data_start="guess"` option.

2.6. Empty lines in the data section are ignored. **\[astropy\]** The reader drops blank lines.

2.7. **Blanks and tabs.** In this document *blank* means the ASCII space character (0x20). The standard does not mention tabs. This document says a file MUST NOT contain tab characters: the format addresses fields by byte position and limits lines by character count, and a tab is one byte that displays as a variable number of columns, so a file with tabs can be byte-correct and still unreadable by eye, which is the format's reason for existing. (CDS reserves tab-separated data for a different file type, `.tsv`, which MRT does not have.)

**\[astropy\]** The implementation is looser than this, in different ways in different places, because the parsers use `\s`:

- Byte-by-byte rows: any run of whitespace (space or tab) separates the fields; `1-<TAB>3<TAB>I3` parses. Blank lines in the data are detected with `str.strip()`, which also strips tabs.  
- Explanations: the writer collapses every run of whitespace in `col.description`, including tabs and newlines, to one space (§4.5.5). The reader joins continuation lines with one space after `strip()`.  
- Data lines: fields are cut by byte position (`line[start:end]`) with no stripping by the splitter; later conversion trims the field, so a tab at a field edge counts as one byte of padding and a tab inside a numeric field is a conversion error. A tab inside a string field is kept as data.  
- The writer emits only spaces, except that it does not inspect string values, so a string column containing a tab is written with it.

---

## 3\. File structure

An MRT file has this shape. Items in angle brackets are described in later sections.

```
Title: <article title>
Authors: <author list>
Table: <table title>
================================================================================
Byte-by-byte Description of file: <file name>
--------------------------------------------------------------------------------
   Bytes Format Units  Label     Explanations
--------------------------------------------------------------------------------
<one row per column, see §4>
--------------------------------------------------------------------------------
<notes, see §5>
--------------------------------------------------------------------------------
<data rows, see §6>
```

### 3.1 Header block

3.1.1. The header consists of three fields, each introduced by a left-flushed keyword and a colon: `Title:`, `Authors:`, `Table:`. `Title` is the title of the submitted article (not of the table). `Authors` lists all authors of the paper in the form `Surname I.I., Surname I.I., ...`. `Table` is the table's own title.

3.1.2. A field value MAY continue over several lines; continuation lines are indented (the AAS example indents them to the column where the value starts).

3.1.3. The header is terminated by an `=` delimiter line.

3.1.4. **\[astropy\]** The reader does not interpret the header: everything before the `Byte-by-byte Description` line is skipped. Leading blank lines are tolerated (`tests/data/cds.dat` has four). The writer emits the three keywords with empty values for the user to fill in by hand, and it does not write any other table metadata.

### 3.2 Byte-by-byte Description block

3.2.1. The block begins with a left-flushed title line

```
Byte-by-byte Description of file: <file name>
```

The file name is informational. **\[astropy\]** The reader matches `Byte-by-byte Description` at the start of the line, case-insensitively, and treats the first such line as the start of the block. The writer always writes `table.dat`.

3.2.2. The title line is followed by exactly three lines: a `-` delimiter, the column heading line, and another `-` delimiter. The heading line is

```
   Bytes Format Units  Label     Explanations
```

The heading is informational; its spacing does not define the layout of the rows that follow. **\[astropy\]** The reader skips these three lines without inspecting them. The writer emits  `Bytes Format Units  Label     Explanations` (one leading blank).

3.2.3. Then follows **one row per data column**, in the order the columns appear in the data (§4), optionally with continuation lines (§4.5.6).

3.2.4. The block is closed by a `-` delimiter line. **\[astropy\]** The reader stops parsing rows at the first delimiter line.

### 3.3 Notes block

3.3.1. Between the closing delimiter of the Byte-by-byte block and the final delimiter before the data, the file MAY carry notes (§5).

3.3.2. **\[astropy\]** The writer emits a single placeholder line `Notes:` here. The user replaces it by hand with `Note (n):` entries, or deletes it. The reader ignores the notes block entirely (it is before the last delimiter, §2.5).

3.3.3. The notes block is closed by a `-` delimiter line, which is the last delimiter in the file.

### 3.4 Data section

See §6. It runs from the line after the last delimiter to the end of the file.

---

## 4\. Byte-by-byte rows

Each row describes one column of the data section and has five fields, separated by one or more blanks, in this order: **Bytes**, **Format**, **Units**, **Label**, **Explanations**. Format, Units and Label are single words. Bytes may contain blanks around its dash (§4.1.1); Explanations is free text.

**\[astropy\]** The reader parses a row with

```
\s* (\d+ \s* -)? \s* (\d+) \s+ ([\w.]+) \s+ (\S+) \s+ (\S+) (\s+ (\S.*))?
```

(`cds.py::re_col_def`): optional start byte and dash, end byte, format, units, label, optional explanation. A line that does not match is a continuation of the previous row's explanation (§4.5.6).

### 4.1 Bytes

4.1.1. The byte range of the column in each data line, **1-based and inclusive**, written `start-end`. Blanks MAY appear around the dash (`1- 8`,  `1-  8`).

4.1.2. For a one-byte column only the single byte number is written (`17`, not `17-17`).

4.1.3. Columns MUST NOT overlap. They need not be contiguous; by convention one blank separates adjacent columns, so successive ranges look like `1- 8`, `10-14`, `16-23`.

4.1.4. **\[astropy\]** The writer computes the width of every column, lays columns out left to right starting at byte 1 with exactly one blank between them, except that no blank follows a column labelled `DE-` (§7.3), and right-aligns the start and end numbers to the width of the largest byte number in the table (so a table whose last byte is 93 writes  `1-11`, `13-23`, …, and one whose last byte is 123 writes   `1- 11`). A single-byte column is written as the number alone, right-aligned the same way, followed by the same trailing blank.

### 4.2 Format

4.2.1. A Fortran-style edit descriptor describing how to read the bytes of the column:

| Code | Meaning | Width | Decimals |
| :---- | :---- | :---- | :---- |
| `An` | character string | `n` required | – |
| `In` | integer | `n` required | – |
| `Fn.m` | real, fixed decimal point | `n` required | `m` required |
| `En.m` | real, exponential notation | `n` required | `m` required |

The width `n` MUST equal the number of bytes in the Bytes field. These four are the only format codes. A vector quantity is written as several columns, one per component.

4.2.2. **\[astropy\]** The reader identifies the type by the first non-digit character of the format, case-insensitively: `A` → string, `I` → integer, `F` and `E` → float; any other letter is rejected. Width and decimals in the Format field are not used to parse the data; the Bytes field is. Floats are converted with Python's `float()`, so either `1.0E-10` or `1e-10` is accepted in an `E` column.

4.2.3. **\[astropy\]** The writer chooses the format from the column's dtype:

- integer dtypes → `In`, with `n` \= the longer of `str(min)` and `str(max)` over the unmasked values;  
- `float64` → `Fn.m`, with `m` \= the largest number of decimals in the default string representation of the unmasked values and `n` \= largest number of integer digits \+ `m` \+ 1, plus 1 if any value is negative; if any value's default representation uses exponential notation the whole column becomes `En.m`, where `n` is the widest such value (+1 for sign) and `m` the largest number of significant digits among the exponential values only (see §13.9);  
- string dtypes → `An`, with `n` the dtype's character length;  
- if the user has set `col.format` or passed `formats=`, the width is taken from the formatted strings and `n`/`m` follow from that.

Values in an `E` column are written in Python's exponent style (`2.9e-09`, `4e+03`), not Fortran's (`0.29E-08`). Both are readable by Fortran list-directed and by every common parser, but a strict Fortran formatted `READ` with `E5.1` would not accept `4e+03`.

### 4.3 Units

4.3.1. A unit is a **single word** with no blanks, in the syntax of the AAS units page:

- `/` divides, `.` multiplies, a trailing integer is a power: `km/s`, `km.s-1`, `erg.s-1.cm-2`, `m2`.  
- `+` and `-` are signs of exponents, not operators: `10+22`, `10-7W/cm2`.  
- The only numeric factor allowed is at the very start of the word: `0.1nm` (Ångström), `10pix/nm`, `1.5x10+11`.  
- A simple unit is a basic symbol optionally preceded by one SI prefix (`uarcsec`, not `mmas`).  
- Values tabulated as decimal logarithms carry the unit in square brackets: `[cm.s-2]` is log10(cm s⁻²), `[-]` or `[---]` a dimensionless logarithm.  
- SI units are preferred; `0.1nm` for Å, `mW/m2` for erg/s/cm², `km/s` rather than `km.s-1` where both are possible.

4.3.2. A column with no unit writes `---`.

4.3.3. The set of recognised basic symbols and prefixes is given on the AAS units page; VizieR accepts a longer list. Common astronomical extensions include `mag`, `Jy`, `pc`, `au`, `arcsec`, `arcmin`, `mas`, `deg`, `h`, `min`, `d`, `yr`/`a`, `solMass`, `solLum`, `solRad`, `Sun`, `pix`, `ct`, `%`.

4.3.4. **\[astropy\]** The writer emits `col.unit.to_string("cds")` (astropy's name for this unit syntax), or `---` when the unit is `None`. As a special case, a unitless column whose name contains `magnitude` (case-insensitive) is written with unit `mag`. The reader parses the field with `Unit(s, format="cds", parse_strict="warn")`; an unrecognised unit becomes an `UnrecognizedUnit` with a warning, and `---` becomes `None`. When a unit word is longer than six characters the writer widens the Units column of the whole Byte-by-byte table, so the heading line no longer lines up with the rows; this is cosmetic.

### 4.4 Label

4.4.1. A label is a **single word** (no blanks). Character restrictions (AAS `/mrt-labels/`):

- the characters `$ @ !`  \\ ^ \~ &\` are not allowed anywhere;  
- the first character may not be one of `+ - * / = . # _ ' " |`;  
- the last character may not be `,` or `;`;  
- parentheses and brackets `( ) [ ] { }` must be balanced;  
- a label may not consist of digits only; a one-character label must be a letter.

The filler label `---` is the one exception to the first-character rule. It marks bytes that hold no data, such as a `:` between hours and minutes. The AAS page prints it as `– –`, a typographic rendering of the dashes. The page does not say whether a table may use it more than once (§4.4.2); CDS allows that (§11.3). Open questions: [issue \#2](https://github.com/taldcroft/aas-mrt-spec/issues/2).

4.4.2. Two columns MUST NOT have the same label.

4.4.3. Standard labels carry implied meaning and, for some, implied limit checks that the AAS checking software enforces. The complete list of pre-defined labels (AAS `/mrt-labels/`, "Predefined labels and their limit checks") is:

| Label | Meaning | Data type | Unit type | Implied limits |
| :---- | :---- | :---- | :---- | :---- |
| `RAh` | right ascension: hours | int |  | `[0,24[` |
| `RAm` | right ascension: minutes | int |  | `[0,60[` |
| `RAs` | right ascension: seconds | float |  | `[0,60[` |
| `RAdeg` | right ascension in decimal degrees | float |  | `[0,360[` |
| `RArad` | right ascension in radians | float |  | `[0,2{pi}[` |
| `DE-` | sign of declination | string |  | `[+-]` |
| `DEd` | declination: degrees (unsigned) | int |  | `[0,90]` |
| `DEm` | declination: arcminutes | int |  | `[0,60[` |
| `DEs` | declination: arcseconds | float |  | `[0,60[` |
| `DEdeg` | declination in decimal degrees | float |  | `[-90,+90]` |
| `DErad` | declination in radians | float |  | `[-{pi}/2,+{pi}/2]` |
| `PosErr` | mean error of position | float | angle | `>= 0` |
| `dRA` | difference in right ascension | float | angle | – |
| `dDE` | difference in declination | float | angle | – |
| `oRA` | offset from a reference position in right ascension | float | angle | – |
| `oDE` | offset from a reference position in declination | float | angle | – |
| `ELON` | ecliptic longitude | float |  | `[0,360[` |
| `ELAT` | ecliptic latitude | float |  | `[-90,+90]` |
| `GLON` | galactic longitude | float |  | `[0,360[` |
| `GLAT` | galactic latitude | float |  | `[-90,+90]` |
| `Epoch` | epoch (`Ep-1900` for a year given as an offset from 1900) | float | time | – |
| `plx` | parallax | float | angle | – |
| `pmRA` | proper motion in right ascension | float | angular speed | – |
| `pmDE` | proper motion in declination | float | angular speed | – |
| `pmX` | proper motion along direction `X` | float | angular speed | – |
| `Seq` | sequential number, e.g. to number objects | int |  | – |
| `Name` | main name of an object or feature | string |  | – |
| `Diam` | diameter | float | angle or length | `>= 0` |
| `MajDiam` | major diameter | float | angle or length | `>= 0` |
| `MinDiam` | minor diameter | float | angle or length | `>= 0` |
| `Axis` | half diameter | float | angle or length | `>= 0` |
| `MajAxis` | major half diameter | float | angle or length | `>= 0` |
| `MinAxis` | minor half diameter | float | angle or length | `>= 0` |
| `PA` | position angle, normally north through east | float |  | `[0,360[` |
| `Rad` | radius | float | angle or length | `>= 0` |
| `HRV` | heliocentric radial velocity | float | velocity | – |
| `RVel` | radial velocity | float | velocity | – |
| `Sep` | separation, angular or linear | float | angle or length | `>= 0` |
| `SpType` | spectral type | string |  | – |
| `MType` | morphological type | string |  | – |
| `Vmag` | apparent magnitude in the V filter (lower-case `m`) | float |  | – |
| `VMag` | absolute magnitude in the V filter (upper-case `M`) | float |  | – |
| `Kmag` | apparent magnitude in the K filter; likewise for other filters | float |  | – |
| `Sp+Index` | spectral index α, for S(ν) ∝ ν^α | float |  | – |
| `Sp-Index` | spectral index α, for S(ν) ∝ ν^-α | float |  | – |
| `Text` | free-format text, e.g. author or title lists | string |  | – |

The Data type and Unit type columns are not on the AAS page; they are this document's reading of each label. Data type is the basic type of the values: `int`, `float` or `string` (Formats `I`, `F`/`E` and `A`, §4.2). Unit type is the kind of physical quantity the Units field (§4.3) is expected to express, named as astropy names it (`Unit.physical_type`): `angle`, `length`, `time`, `velocity`, `angular speed`. Unit type is blank in three cases: the quantity has no unit (`Seq`, `Name`, `Sp+Index`); the label itself fixes the unit (`RAh`, `RAdeg`, `DEm`, …); or the label's implied limits fix it, as `[0,360[` and `[-90,+90]` do degrees for `ELON`, `ELAT`, `GLON`, `GLAT` and `PA`. Magnitude labels (`Vmag`, …) are also blank: astropy gives `mag` no physical type. What the Units field should hold in the second and third cases, the unit named by the label or `---`, is an open question; published tables and the astropy writer give the unit (`h`, `min`, `s`, `deg`, `arcmin`, `arcsec`; §7.3, §9). See [issue \#4](https://github.com/taldcroft/aas-mrt-spec/issues/4).

In a limit, a bracket facing outward excludes the bound: `[0,24[` is 0 ≤ x \< 24. The AAS page prints the `GLAT` limit without its closing bracket; `[-90,+90]` is meant.

A label's implied limits can be overridden for numeric columns by an explicit limits block in the explanation; `[]` removes them (§4.5.2).

4.4.4. **Prefixes** relate a column to another column `label`. The table is the one on the AAS page (`/mrt-labels/`, "Prefixes and suffixes for reference labels"), in the same order and wording:

| Symbol | Explanation | Default Limits |
| :---- | :---- | :---- |
| `a_label` | aperture used for parameter `label` | `>=0` |
| `B_label` | upper bound parameter `label` | – |
| `b_label` | lower bound on parameter `label` | – |
| `d_label` | for a number of degrees of freedom or for number of digits on parameter `label` | `>0` |
| `E_label` | mean error (upper uncertainty) on parameter `label` | `>=0` |
| `e_label` | mean error ({sigma}, or lower uncertainty) on parameter `label` | `>=0` |
| `f_label` | flag on parameter `label` | – |
| `l_label` | limit flag on parameter `label` | `[<>]` |
| `m_label` | multiplicity index on parameter `label` to resolve ambiguities | – |
| `n_label` | note (remark) on parameter `label` | – |
| `o_label` | number of observations on parameter `label` | `>=0` |
| `q_label` | quality on parameter `label` | – |
| `r_label` | reference (source) for parameter `label` | – |
| `u_label` | uncertainty flag on parameter `label` | `[ :]` |
| `w_label` | weight of parameter `label` | `>=0` |
| `x_label` | unit in which parameter `label` is expressed | – |

The CDS standard defines three more prefixes, `D_`, `L_` and `s_`, that the AAS page does not list. Whether they are allowed in MRT is an open question: [issue \#3](https://github.com/taldcroft/aas-mrt-spec/issues/3).

**Suffixes** designate components of a date, time or angle, e.g. `Obs.Y`, `Obs.M`, `Obs.D`, `Obs.h`, `Obs.m`:

| Suffix | Meaning | Implied limits |
| :---- | :---- | :---- |
| `.Y` | year (all four digits) | – |
| `.M` | month, as name or number | `[1,12]` |
| `.D` | day of month (2 digits) or day of year (3 digits) | `[1,31]` or `[1,366]` |
| `.h` | hours | `[0,24[` |
| `.m` | minutes | `[0,60[` |
| `.s` | seconds | `[0,60[` |
| `.d` | degrees | `[0,360[` |

4.4.5. **\[astropy\]** The writer uses the column name verbatim as the label, with two exceptions: a column with no name is labelled `Unknown`, and `SkyCoord` columns are decomposed into standard-labelled components (§7.3). Nothing is validated; choosing conforming labels (and `e_` style relative names) is the user's responsibility, via `Table.rename_column` before writing.

### 4.5 Explanations

The explanation is free text describing the column, optionally preceded by a **check prefix** and optionally followed by a **note reference**. Its grammar is

```
explanation  := [ "*" ] [ limits ] [ null ] [ order ] [ blank ] text [ blank "(" n ")" ]
limits       := bracket contents bracket
bracket      := "[" | "]"
null         := "?" [ "=" value ] | "!"
order        := "+" | "+=" | "-" | "-="
```

The three checks, when present, appear **in this order (range, NULL, order) with no embedded blanks**, and the whole check prefix is the first word of the explanation. The leading `*` is an extended-notes marker inherited from CDS (§11.4); it is not used in AAS practice but a reader MUST tolerate it.

#### 4.5.1 Position

The check prefix, if any, MUST start at the first character of the explanation. The only character permitted before an opening bracket is `*`. The AAS data editor's restatement (\#20827):

> If a limit block exists then the first character of the Explanation column must be a square bracket. Nothing can come before the limit block except an asterisk. The null flag (`?` or `?=`) must go after the limit block, not before.

Consequence: an explanation whose text legitimately begins with `[` cannot be written as such, because any conforming reader will take the bracketed word as a limits block. `[Fe/H] abundance` is therefore **not** a valid explanation for a column that has no limits; `Metallicity [Fe/H]` or `rms uncertainty on [Fe/H]` are fine, since the brackets are not the first character. **\[astropy\]** The writer rejects a description whose body starts with `[` or `]` when it carries no limits (\#20827; see §13.1 for the current defect in the opposite direction).

#### 4.5.2 Limits

A limits block is delimited by square brackets, in the usual mathematical interval notation: the first bracket may be `[` (lower bound included) or `]` (excluded), and the last bracket may be `]` (upper bound included) or `[` (excluded).

**Numeric columns (I, F, E).** The contents are two numbers separated by `/` or `,`: `[0/10]`, `[-90,+90]`, `[0.5/10]`, `[1e-3/1]`. So `[0,24[` is 0 ≤ x \< 24 and `]350,650[` is 350 \< x \< 650\. Either number may be omitted: `]0,]` is strictly positive, `[,0]` is zero or negative. `[]` means *no range check* and is required as a placeholder when a `!` or an order flag is given without limits.

Limits MUST express **actual** physical or definitional limits of the quantity (a flag with values 1 and 2 is `[1,2]`; a position angle is `[0,360[`). They MUST NOT be the range of the values that happen to be in the table, and MUST NOT be the range implied by the format (`[-999,9999]` for an `I4`). **\[astropy\]** Since \#20646 the writer never generates limits from the data; a limits block appears only if the user put one in `col.description`.

**Character columns (A).** The contents are the set of characters allowed in the column, with `-` for a range: `[ABC]`, `[A-F]`, `[ :?]` (blank, colon or question mark), `[+-]`. Bracket direction has no meaning for character sets. A `-` that is itself a member must be first or last. Character-set limits are rarely useful and SHOULD be omitted unless the set is meaningful (e.g. a documented flag column). **\[astropy\]** Never generated.

#### 4.5.3 NULL flag

A NULL (missing, unspecified) value in the data is written as **all blanks** in the column's byte range. The flag states the column's policy:

| Flag | Meaning |
| :---- | :---- |
| *(none)* | default: NULLs allowed for `A` columns, **not allowed** for numeric columns |
| `?` | NULL (all-blank field) allowed. **Required for any numeric column that has blank entries.** |
| `?=value` | in addition, the given numeric `value` in the data means NULL (`?=99.99`, `?=-9.9`). No blank between `?`, `=` and the value. |
| `?=-` | NULL is written as a run of dashes (`-`, `--`, `---`, `----`) |
| `!` | NULL forbidden; the column is never blank |

In AAS practice the `!` flag is not used, and NULLs are written as blanks (plain `?`) or, for legacy numeric data, with `?=value`. NaN and infinity are **not** valid values in a numeric column and are not an alternative way to write NULL (§6.4).

**\[astropy\]** On read, `?` makes blank fields masked; `?=value` additionally masks fields equal to `value` (and `?=-` masks one to four dashes). The fill value under the mask is `nan` for floats and `0` for integers. Blank numeric fields in a column without `?` are also masked, by the generic blank handling of `ascii.read`, so a missing `?` does not stop astropy reading a file; it is still a format error. The `!` flag is not interpreted on read and stays in `col.description`. On write, every `MaskedColumn` (whether or not any element is actually masked) gets `?`, inserted after the limits block if there is one, and masked elements are written as blanks.

#### 4.5.4 Order flag

Immediately after the NULL flag (or after the limits, or after `[]`), one of `+` (strictly increasing down the table), `+=` (non-decreasing), `-` (strictly decreasing), `-=` (non-increasing). **\[astropy\]** Consumed and discarded on read; never written.

#### 4.5.5 Text

The descriptive text follows the check prefix, separated from it by a blank. The standard allows the text to start immediately after the prefix with no blank (`?Uncertainty`, `[-2,1]?log, temperature`); this is valid but ugly, and writers SHOULD emit exactly one blank. The text SHOULD be brief, and MUST NOT be empty: a column with no explanation is not acceptable for publication (\#18390, \#20827). **\[astropy\]** The writer normalises runs of whitespace (including newlines) in `col.description` to single blanks and writes `limits` \+ `null` \+ one blank \+ text. An empty or blank-only text is deprecated in astropy 9.0 (warning) and will become an error. A column whose `description` is `None` is written with the placeholder text `Description of <label>` (this default is itself under discussion, \#18390).

#### 4.5.6 Continuation lines

An explanation that does not fit on the row's line (80-character limit) continues on following lines, indented to the first character of the Explanations column **plus one**. **\[astropy\]** The writer wraps rows longer than 80 characters at blanks and indents continuation lines by that amount. The reader appends any line that does not parse as a row to the previous row's explanation, joined by a single blank; a line that does parse as a row but whose format letter is unknown *and* whose unit is unrecognised is also treated as a continuation (this covers continuation text that happens to start with a number).

#### 4.5.7 Note reference

A note reference is a parenthesised integer as the **last** word of the explanation: `Source classification (1)`. The number refers to a `Note (1):` entry in the notes block. **\[astropy\]** The reference is left in `col.description` unchanged; nothing resolves it.

#### 4.5.8 Examples

```
[0/10]? Flux of thing            limits, NULL allowed, text
?=-99.9 Distance                 NULL allowed, -99.9 means NULL
[1,2] Light-curve type (1)       integer limits, note reference
[ZL-] Detection significance     character set for an A1 column
[]! Running number               no range check, NULL forbidden
[]+ Julian date                  no range check, strictly increasing
? The K band extinction (2)      NULL allowed (masked column)
rms uncertainty on [Fe/H]        brackets inside text are fine
Metallicity                      no prefix at all
```

Invalid:

```
[Fe/H] abundance                 reads as a limits block
? [0/10] Flux                    NULL flag before limits
[0/10] ? Flux                    blank inside the check prefix
[-3.31/-1.5] Metallicity         limits copied from the data (not invalid syntax, but wrong)
                                 (empty) no text
```

---

## 5\. Notes

5.1. Notes are free text placed between the Byte-by-byte block's closing delimiter and the final delimiter. Each note starts with a left-flushed header `Note (n):` where `n` is the number referenced in an explanation; the text of the note follows on the same line and/or on indented continuation lines.

5.2. Notes are added by hand after the writer has produced the file. **\[astropy\]** Neither read nor written.

5.3. Example (from the AAS explanation page). Two columns reference notes; the second note is a key list, with the header on its own line and the entries indented:

```
--------------------------------------------------------------------------------
   Bytes Format  Units   Label    Explanations
--------------------------------------------------------------------------------
   1-  5  A5     ---     Cluster  Abell cluster designation
   7- 22  A16    ---     Name     Galaxy name (1)
  24- 25  I2     h       RAh      Right Ascension 1950 (hours)
  27- 28  I2     min     RAm      Right Ascension 1950 (minutes)
  30- 33  F4.1   s       RAs      Right Ascension 1950 (seconds)
      35  A1     ---     DE-      Declination 1950 (sign)
  36- 37  I2     deg     DEd      Declination 1950 (degrees)
  39- 40  I2     arcmin  DEm      Declination 1950 (minutes)
  42- 43  I2     arcsec  DEs      Declination 1950 (seconds)
  47- 51  F5.2   mag     B(0)     []? Integrated magnitude
      52  A1     ---     n_B(0)   [RMCPHK] Origin of B(0) (2)
  55- 59  I5     km/s    RV       Velocity
  62- 64  I3     km/s    e_RV     Mean error on RV
--------------------------------------------------------------------------------
Note (1): Names with RA given with five digits are normally from
    Zwicky catalogues; the other (with four digits in RA, starting or
    not with the letter A) are anonymous galaxies.
Note (2):
    C = CCD photometry (CfA redshift survey 1992)
    H = Zwicky magnitude split by observers
    K = Markarian catalogue of galaxies (1967)
    M = MCG (Vorontsov-Velyaminov et al. 1962-68)
    P = observer's eye estimate
    R = RC1 (de Vaucouleurs & de Vaucouleurs 1964)
--------------------------------------------------------------------------------
```

The example also shows the `[]` placeholder on `B(0)`, so that its `?` can be given without a range check, and a character-set limit `[RMCPHK]` on the `A1` column `n_B(0)`.

---

## 6\. Data section

6.1. Each data line holds one row. Fields occupy the byte ranges declared in the Byte-by-byte block. Bytes not covered by any column (the single blank between columns) MUST be blank.

6.2. Numeric fields are **right-justified** in their byte range; character fields are **left-justified**. A field narrower than its range is padded with blanks.

6.3. A NULL field is entirely blank (or, with `?=value`, holds the sentinel value).

6.4. Numeric fields MUST hold finite numbers. `NaN`, `nan`, `inf` and `Infinity` are not allowed in any numeric column, and NaN is not a representation of NULL. A value that is unknown is written as NULL; a value that is a computational artefact is the author's problem to clean up. **\[astropy\]** Since \#20723 the writer raises `ValueError` naming every float column with a non-finite unmasked value; masked NaNs are fine and become blanks.

6.5. Values SHOULD be given at the precision justified by their uncertainties. Dumps at full floating-point precision (`192.76712053605200`) are returned by the AAS data editors for rounding. Data reproduced from a published catalogue must be reproduced exactly and referenced.

6.6. Declination is written with its sign in a separate one-byte `DE-` column (`+`/`-`) immediately before the unsigned `DEd` column. The other sexagesimal components are unsigned.

6.7. Lines need not be padded to a common length, but the last column's field extends to its declared end byte. **\[astropy\]** The writer pads every field to its column width and joins fields with a single blank, except that no blank follows a `DE-` field (§7.3), so all data lines have the same length (the last end byte); there is no trailing blank after the last column. Tabs are never written.

---

## 7\. Mapping from an astropy `Table` **\[astropy\]**

This section specifies what the astropy writer does with a table. It is normative for astropy's output and informative for other implementations.

### 7.1 Column types

| astropy column | Format | Notes |
| :---- | :---- | :---- |
| integer dtype (`int8`…`int64`, `uint*`) | `In` | width from min/max |
| `float64` | `Fn.m` / `En.m` | §4.2.3 |
| string dtype (`U`, `S`) | `An` | width \= dtype length |
| `MaskedColumn` of any of the above | as above | `?` added; masked → blank |
| `Quantity` (in a `QTable`) | by dtype | unit from the quantity |
| `Masked(Quantity)` | by dtype | mask preserved |
| `SkyCoord` | several columns | §7.3 |
| `Time`, `TimeDelta` | `An` | converted to strings via `str()`; convert to a numeric column with a unit before writing |
| other mixins / object dtype | `An` | `str()` of each element |
| `float32`, `float16` | – | **not supported**: not recognised as float, falls into the string branch and fails (§13.8) |
| `bool` | – | **not supported**: same failure (§13.8) |
| empty table | – | `NotImplementedError` |

The writer works on a copy; the input table is not modified.

### 7.2 Per-column metadata

- `col.name` → Label (§4.4.5).  
- `col.unit` → Units (§4.3.4).  
- `col.description` → Explanations (§4.5). The string is parsed into limits, NULL flag and text; the NULL flag is replaced by `?` for a `MaskedColumn`; the parts are re-joined canonically. `None` → `Description of <name>`.  
- `col.format` / `formats=` → field width and decimals (§4.2.3). Leading-zero formats (`07.4f`) are preserved, which is how zero-padded `RAs`/`DEs` are produced.  
- `col.meta`, `table.meta` → not written.

### 7.3 Coordinate columns

A `SkyCoord` column (or a `Column` whose elements are all `SkyCoord`) is replaced by component columns appended at the end of the table, provided the table does not already have columns with those labels:

- Frames with `ra`/`dec`: seven columns `RAh` (`I2`, `h`), `RAm` (`I2`, `min`), `RAs` (`F13.10`, `s`), `DE-` (`A1`, `---`), `DEd` (`I2`, `deg`), `DEm` (`I2`, `arcmin`), `DEs` (`F12.9`, `arcsec`), with descriptions `Right Ascension (hour)` … `Sign of Declination`, `Declination (degree)` … `Declination (arcsec)`. `DE-` is `-` for a declination below zero and `+` otherwise (so a declination of `-0.0` is written `+`); it is taken from the declination itself, not from the integer degrees, which are zero for -1° \< Dec \< 0°. `DEd`, `DEm` and `DEs` are unsigned, and `DEd` is zero-padded to two digits. `DE-` is written directly before `DEd` with no blank between them, e.g. `-00 17 56.7`. A table that already has a column with any of these seven labels, `DE-` included, does not get them.  
- Galactic: `GLON`, `GLAT` (`F16.12`, `deg`, `Galactic Longitude` / `Galactic Latitude`).  
- Ecliptic frames: `ELON`, `ELAT`, with the frame name in parentheses in the description when it is not plain `ecliptic`.  
- Heliographic / helioprojective: `HLON`/`HLAT`, `HPLN`/`HPLT` likewise.  
- Any further `SkyCoord` column of a kind already present, or of an unrecognised frame, is written as a single `An` string column with a `UserWarning`.

The default precisions (`F13.10` seconds, `F12.9` arcseconds, `F16.12` degrees) match 1e-15 relative precision of the original coordinate and are far beyond what should be published; set `formats={'RAs': '07.4f', 'DEs': '06.3f'}` or similar.

The rule that no blank follows `DE-` is keyed on that label alone, whatever the column holds and whatever follows it, because the label has a fixed meaning (§4.4.3). So a table read from an MRT file, which has separate `DE-` and `DEd` columns, is written back in the same `-00` layout. A user-supplied `DEd` column with no `DE-` column is written as an ordinary integer column; nothing checks that it is unsigned or within \[0,90\].

### 7.4 Byte-by-byte layout

The writer formats the Byte-by-byte rows as a fixed-width table with one blank between fields: Bytes (right-aligned, §4.1.4), Format (left, min width 6), Units (left, min width 6), Label (left, width \= longest label, min 7), Explanations (left, width \= longest explanation, min 16, padded with trailing blanks). Rows longer than 80 characters are wrapped (§4.5.6).

---

## 8\. Reading **\[astropy\]**

8.1. `Table.read(f, format="ascii.mrt")` parses an MRT file. (`format="ascii.cds"` reads the same single-file layout; see §11.6.)

8.2. What survives a read: column names (labels), dtypes (from the format letter), units, descriptions (with the check prefix removed when a `?` is present, see 8.3), masks. What does not: title/authors/table, notes, limits semantics, order flags, the `!` flag, note references (left in the text).

8.3. Precisely which prefix is stripped from the description on read: the reader applies

```
(?P<limits>[\[\]]\S*[\[\]])? \? ((?P<equal>=)(?P<nullval>\S*))? (?P<order>[-+]?[=]?) (\s*(?P<descriptiontext>\S.*))?
```

to the explanation. If it matches, the description becomes `descriptiontext` and the NULL information is applied. If it does not match (no `?` at that position), the description is left exactly as written, including any limits block, `!` or order flag. So `[1/5]? Limits then null` reads back as `Limits then null`, but `[1/5]+ Order` and `! Never null` read back unchanged.

8.4. Round trip. A table written by astropy and read back preserves names, dtypes (`int64`/`float64`/`str`), units, masks, and descriptions **except** that: the `Description of x` placeholder comes back as text; a limits block on a non-masked column stays in the description while one on a masked column is stripped; `float32`, `bool`, `Time` and most mixins do not survive (§7.1); and formatted precision is whatever was written.

---

## 9\. Complete example

Written by astropy (after \#20646/\#20723/\#20827), then with notes and header filled in by hand:

```
Title: Spitzer Observations of NGC 1333: A Study of Structure and Evolution
       in a Nearby Embedded Cluster
Authors: Gutermuth R.A., Myers P.C., Megeath S.T., Allen L.E., Pipher J.L.,
         Muzerolle J., Porras A., Winston E., Fazio G.
Table: Spitzer-identified YSOs: Addendum
================================================================================
Byte-by-byte Description of file: datafile3.txt
--------------------------------------------------------------------------------
   Bytes Format Units  Label  Explanations
--------------------------------------------------------------------------------
   1-  3 I3     ---    Index  Running identification number
   5-  6 I2     h      RAh    Hour of Right Ascension (J2000)
   8-  9 I2     min    RAm    Minute of Right Ascension (J2000)
  11- 15 F5.2   s      RAs    Second of Right Ascension (J2000)
      17 A1     ---    DE-    Sign of the Declination (J2000)
  18- 19 I2     deg    DEd    Degree of Declination (J2000)
  21- 22 I2     arcmin DEm    Arcminute of Declination (J2000)
  24- 27 F4.1   arcsec DEs    Arcsecond of Declination (J2000)
  29- 68 A40    ---    Match  Literature match
  70- 75 A6     ---    Class  Source classification (1)
  77- 80 F4.2   mag    AK     ? The K band extinction (2)
  82- 86 F5.2   ---    Fit    ? Fit of IRAC photometry (3)
--------------------------------------------------------------------------------
Note (1): Asterisks mark "deeply embedded" sources with questionable IRAC
          colors or incomplete IRAC photometry and relatively bright
          MIPS 24 micron photometry.
Note (2): Only provided for sources with valid JHK_S_ photometry.
Note (3): Defined as the slope of the linear least squares fit to the
          3.6 - 8.0 micron SEDs in log{lambda} F_{lambda} vs log{lambda} space.
--------------------------------------------------------------------------------
  1 03 28 39.09 +31 06 01.9                                          I*           1.35
  2 03 28 40.11 +31 05 59.8 LkHa 270                                 II     2.10  0.04
```

Points to notice: `DE-` is a one-byte column written as `17`, not `17-17`; `AK` and `Fit` are blank in row 1 and carry `?`; the `Class` note reference is the last word; no column has a limits block, because none of these quantities has a physical limit worth stating.

---

## 10\. Validation checklist

A conforming MRT file satisfies all of the following. Items marked ✔ are checked by astropy on write (as of \#20827); the rest are the author's responsibility and are checked by the AAS data editors.

|  | Rule | astropy |
| :---- | :---- | :---- |
| 1 | ASCII only | – |
| 2 | Metadata lines ≤ 80 chars | ✔ (wraps) |
| 3 | Three header fields, `=` delimiter, Byte-by-byte block, `-` delimiters, notes, data | ✔ |
| 4 | Bytes ranges 1-based, non-overlapping, width \= Format width | ✔ |
| 5 | Format ∈ {A, I, F, E} with explicit width | ✔ |
| 6 | Units in the AAS syntax, `---` if none | ✔ (via `to_string("cds")`) |
| 7 | Labels single words, unique, allowed characters | – |
| 8 | Standard labels where applicable; `e_`/`f_`/… relative labels | – |
| 9 | Explanation present and non-empty | ✔ (deprecation warning) |
| 10 | Check prefix first, order range–NULL–order, no embedded blanks | ✔ |
| 11 | Limits are real limits, not data ranges | ✔ (never generated) |
| 12 | Explanation text does not start with `[`/`]` unless it is a limits block | ✔ |
| 13 | `?` on every numeric column with blanks | ✔ (from mask) |
| 14 | No NaN/inf in numeric columns | ✔ |
| 15 | NULL \= blank field | ✔ |
| 16 | Precision consistent with uncertainties | – |
| 17 | `DE-` sign column for sexagesimal declination | ✔ (from `SkyCoord`) |
| 18 | Notes filled in; `(n)` references resolve | – |
| 19 | Title/Authors/Table filled in | – |

---

## 11\. Relationship to the CDS catalogue standard

MRT is a profile of the CDS *Standards for Astronomical Catalogues v2.0* (Ochsenbein, February 2000), which defines the `ReadMe` description file used by VizieR. The AAS page says that MRT "follows most of the conventions" of that standard. This section lists what MRT takes from it unchanged, what it drops, and what it restricts. It is informative; nothing in §2–§10 depends on it.

### 11.1 Shared unchanged

The Byte-by-byte Description table (§4) is the CDS one: the five fields, the Bytes syntax, the `A I F E` formats, the unit syntax (CDS §3.2), the label character rules and standard labels and prefixes (CDS §3.3), the check prefix with its range / NULL / order parts (CDS §3.4), the 80-character line limit and indented continuation lines (CDS §3.1), and the `Note (n):` form of notes (CDS §3.5). The AAS units and labels pages are abridged copies of the CDS sections.

### 11.2 File layout

|  | CDS | MRT |
| :---- | :---- | :---- |
| Files | a `ReadMe` plus one or more data files (`.dat`, `.tsv`, `.csv`, `.fits`, …); split files `table.dat.00`, `.01`, … | one file |
| Leading metadata | catalogue designation line; title(s), authors, `<reference>` and `=bibcode` lines; `ADC_Keywords:`, `Keywords:`, `Mission_Name:`; `Abstract:`/`Description:`; optional `Objects:` sub-table; `File Summary:` table; `See also:`; `Nomenclature Notes:` | `Title:`, `Authors:`, `Table:` only |
| Trailing metadata | global notes, `History:`, `Acknowledgements:`, `References:`, `Author's address:`, and a final `(End) <name> <date>` line | none; the data follow the notes |
| Byte-by-byte title | may name several data files (`…of file: lmc.dat smc.dat`) and may carry a header-line count, `(12 headlines)` or `(# headlines)` | names one file; no header-line count |
| File names | MS-DOS style: ≤ 8 \+ 3 characters, alphanumerics, `-` and `_` | not applicable |
| Delimiters | also used, shorter and indented, inside the `Objects:` and `File Summary:` sub-tables | only the top-level 80-character lines |

### 11.3 Formats, labels, flags

|  | CDS | MRT |
| :---- | :---- | :---- |
| Iteration factor in Format (`3I2`, an array of three integers) | allowed | not used; vectors are separate columns. **\[astropy\]** not supported |
| Filler label `---` for bytes to skip (e.g. a `:` between hours and minutes) | allowed, may repeat | allowed: AAS `/mrt-labels/` defines the same filler label (printed there as `– –`, a typographic rendering of the dashes). The page does not say it may repeat, and states the label-uniqueness rule (§4.4.2) without an exception for it |
| `!` NULL flag | defined | defined, not used in practice |
| `?=-` dashed NULL | defined, common in older catalogues | tolerated on read, not written |
| Out-of-range sentinels (`999.99`) as NULL | noted as a FORTRAN-user alternative | not used; NULL is blank |

### 11.4 Notes

CDS defines three note mechanisms; MRT uses only the first.

| Form | Reference in explanation | Header in notes block |
| :---- | :---- | :---- |
| numbered note | `(n)` as the last word | `Note (n):` |
| per-label note | `*` as the first character, before any limits block | `Note on label:` |
| global note (shared by several tables of a catalogue) | `(Gn)` as the last word | `Global Notes:` then `Note (Gn):` |

An MRT reader MUST tolerate a leading `*` in an explanation (§4.5), since the AAS explanation page inherits the sentence that permits it; nothing else from the other two forms applies.

### 11.5 Typographic conventions

CDS text sections use `^2^` for exponents, `_2_` for indices and `{delta}` for symbols. MRT does not define these; explanation text is plain.

### 11.6 astropy

**\[astropy\]** `format="ascii.cds"` and `format="ascii.mrt"` share one reader (`cds.py`); `Mrt` only adds the writer. `ascii.read(datafile, format="cds", readme="ReadMe")` reads a CDS catalogue with a separate description file: the `Byte-by-byte Description of file:` names are matched against the data file's name with shell wildcards, and a data file split into `name.00`, `name.01`, … (optionally `.gz`) is read and stacked. None of this applies to MRT. astropy does not write CDS `ReadMe` files.

---

## 12\. Decisions recorded in the astropy discussions

These are the clarifications that the published standard does not state and that this document relies on. Each is attributed.

| \# | Decision | Source |
| :---- | :---- | :---- |
| D1 | Limits are never inferred from data. They appear only when the author writes them in the description. | \#18389, \#20646 (augustfly, hamogu) |
| D2 | The same holds for character-set limits on `A` columns; the `[[0.   0.   0.06]]` that the old writer produced was wrong. | \#20646 (augustfly) |
| D3 | NaN/inf are not allowed in MRT data at all; NaN is not a NULL. Masked → blank is the only NULL representation astropy writes. | \#20646, \#20723 (augustfly) |
| D4 | The null flag goes **after** the limits block: `[0/10]? desc`, never `? [0/10] desc`. | \#20646 review, \#20827 |
| D5 | Nothing but `*` may precede a limits block. | \#20827 (augustfly) |
| D6 | A description starting with `[` that is not a limits block (`[Fe/H] ...`) is an error, because it will be read as limits. Brackets later in the text are fine. | \#20827 (augustfly) |
| D7 | The text may follow the check prefix with no blank; writers should emit one blank. | \#20827 (augustfly, neutrinoceros) |
| D8 | Multi-line descriptions are valid; they are normalised to single blanks and re-wrapped at 80 characters. | \#20827 |
| D9 | An empty description is not acceptable for publication; astropy warns in 9.0 and will raise later. | \#18390, \#20827 (hamogu, augustfly) |
| D10 | AAS uses `?` and `?=value`; `!` exists in the standard but is not used in practice. | \#20646 (augustfly) |
| D11 | Validation should catch the simple and obvious cases, not aim for completeness. | \#20827 (hamogu) |
| D12 | The reader strips trailing whitespace from descriptions; continuation lines are joined with single blanks. | \#20740 |
| D13 | The sign of declination is written as its own `DE-` column, taken from the declination itself, with unsigned `DEd`. The writer recognises that column by its label alone. | \#21176 (taldcroft) |

---

## 13\. Known defects and open questions in the astropy implementation

This section covers the astropy reader and writer only. Open questions about the specification itself are tracked as issues at [https\://github.com/taldcroft/aas-mrt-spec/issues](https://github.com/taldcroft/aas-mrt-spec/issues).

Items 13.1–13.5 are defects in the \#20827 branch identified in review; this document specifies the intended behavior above and the defect here. Items 13.6–13.12 are open, except 13.10, which is resolved.

13.1. **Limits regex too narrow.** The writer's limits pattern `[\[\]][\w/]*[\[\]]` rejects `-`, `.`, `,` and exponents, so `[-90/90] Declination` and `[0.5/10] x` raise `ValueError` instead of being written. Intended: a numeric limits block is two numbers (each optional) separated by `/` or `,`, in brackets facing either way.

13.2. **`?=value` broken on write.** The parser takes only the bare `?` as the NULL flag and puts `=value` into the text, so `?=-99.9 Distance` is written as `? =-99.9 Distance` and the sentinel is lost on re-read. Intended: `=value` and the order flags are part of the check prefix and are written without blanks.

13.3. **Bracketed labels taken as limits.** `[Fe/H] abundance` on a masked column is written as `[Fe/H]? abundance` and reads back as `abundance`. Intended: with a numeric limits grammar, `[Fe/H]` is not a limits block; the writer should warn (D6) rather than silently reorder.

13.4. **`!` overridden silently.** A `! never null` description on a `MaskedColumn` is written as `? never null`. Intended: warn or raise, since the data and the declaration disagree.

13.5. **Empty-description warning.** Emitted twice per masked column, from inside the dataclass rather than from the writer, without the column name. Intended: one warning per `write()` listing the offending columns, with a `stacklevel` pointing at the user's call.

13.6. **Non-ASCII.** Should the writer reject non-ASCII characters in descriptions, labels and string data? Proposed in \#20827, unanswered. This document says the format is ASCII (§2.2).

13.7. **`[]` placeholder.** The standard allows `[]` (no range check), and requires it before a bare `!` or order flag. The current writer rejects `[]` as "invalid limits expression". Decision needed; this document follows the standard.

13.8. **Unsupported dtypes.** `float32`/`float16` and `bool` columns fail with an unhelpful `Invalid format for column` error because the writer tests for `float64` and otherwise assumes strings. They should either be converted (`float32` → `F`, `bool` → `A1` or `I1`) or rejected with a clear message.

13.9. **`E` format precision.** When a float column mixes exponential and fixed representations, the precision of the `E` format is taken from the exponential values only, so `[1e-10, 2500.0]` is written as `E5.1`: `1e-10`, `2e+03`. Data loss.

13.10. **`DEd` without `SkyCoord`.** Resolved by \#21176. A user column named `DEd` used to trigger the insertion of a `DE-` row whether or not its first byte was a sign, producing a Byte-by-byte row that did not match the data. `DE-` is now a real column (§7.3) and a lone `DEd` column is written as an ordinary integer column.

13.11. **Default description.** `Description of <label>` looks finished and is never replaced by authors (\#18390). Proposals: an empty default plus a warning (which \#20827 starts), or a visibly wrong placeholder.

13.12. **Reading `!` and order flags.** The reader only recognises a check prefix that contains `?`. `[1/5]+ text` and `[]! text` read back with the prefix still in the description. Harmless, but asymmetric with the writer.  
