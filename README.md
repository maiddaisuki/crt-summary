# CRT Summary

This repository lists public symbols available in Microsoft C Runtime Library (CRT).  
For each listed symbol, there is also a link to Microsoft documentation
for that symbol.

The symbols are listed in separate files, which are grouped by the following
criteria:

- Origin of the symbol (see [Headers/README.md](/Headers/README.md) for details)
- Header file where symbol is declared
- Functionality: header files like `stdlib.h` declare many functions which are
  used to perform different tasks. For example, memory allocation functions
  like `malloc` are grouped separately from character set conversion functions
  like `mbtowc`.

You can browse symbols in two ways:

- by header file they are declared in, from [Header](/Headers) directory
- by functionality, from [Topics](/Topics) directory

Please note that most of internal CRT symbols, even if documented by Microsoft,
are not listed.

There is also some additional information in [Misc](/Misc/) directory.

All information in this repository is based on Microsoft documentaion for UCRT:

- <https://learn.microsoft.com/en-us/cpp/c-runtime-library/c-run-time-library-reference>
