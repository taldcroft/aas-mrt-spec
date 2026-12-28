Standard for Documentation of  
Astronomical Catalogues

This document details the standards adopted for the documentation of astronomical catalogues in its version Version 2.0 ([pdf](catstd.pdf)), dated February 2000. [A short overview](submit.htx) of the conventions, with some tips on how to fill the `ReadMe` file, is also available.

The complete documentation is available as [PDF](catstd.pdf) or [gzipped PostScript](catstd.ps.gz) file.

## Contents of the Document

1.  [Introduction: The Question of Standards](catstd-1.htx)
2.  [Catalogue Files & Directories](catstd-2.htx)
3.  `ReadMe` file Contents
    1.  [Structure of the ReadMe file](catstd-3.1.htx)
    2.  [The Units](catstd-3.2.htx)
    3.  [The Labels](catstd-3.3.htx)
    4.  [Optional Ranges and Data Checking specifications](catstd-3.4.htx):
        - specifying a [range of allowed values](catstd-3.4.htx#range)
        - specifying [NULL (unspecified) values](catstd-3.4.htx#NULL)
        - specifying the [sort order](catstd-3.4.htx#order)
    5.  [Lengthy Notes and Texts](catstd-3.5.htx)
    6.  [Transformation to FITS](catstd-3.6.htx)
4.  [The cdsclient package](catstd-4.htx)
5.  Selected *Manual Pages*
    - [acut](acut.htx), a utility which helps to rearrange columns in a file
    - [trcol](trcol.htx), a shorter utility to just remove or transform columns in a file
    - **[anafile](anafile.htx)**, the program which checks that the data conform to their description.  
    - [tofits](tofits.htx), a program which converts standardized files into FITS tables.
    - [cdspyreadme](https://github.com/cds-astro/cds.pyreadme/) Python package dedicated for authors to build ReadMe and standardizes ASCII tables.

    The corresponding programs (for Unix-like platforms) can be downloaded as the two files [acut.tar.gz](ftp://cdsarc.cds.unistra.fr/pub/sw/acut.tar.gz) for the programs acut and trcol [anafile package](http://cds.u-strasbg.fr/resources/doku.php?id=anafile) for the programs anafile and tofits.

/srv/httpd/Pages/doc/catstd.htx
