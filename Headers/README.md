# Header Files

The subdirectory contains symbols grouped by their _origin_ and header file
they are declared in. Within each header file, symbols may be further grouped
by their functionality.

## Origin

The symbols which have the same _origin_ are located in the same subdirectory.

The subdirectories are:

- `ISO`, symbols which are part of ISO C
- `Microsoft`, Microsoft-specific symbols
- `POSIX`, Microsoft-specific symbols which resemble POSIX functions

There are, however, three more subdirectories:

- `Wide`
- `Locale`
- `Size`

All of them contain Microsoft-specific symbols.

For each functions which takes an argument of `char *`, CRT also provides
a version which takes `wchar_t *` instead, such functions are listed in `Wide`
subdirectory.

`msvcr80.dll` introduced type `_locale_t` which represents a locale object.
For many locale-dependant functions, CRT provides a locale-specifc version
(with `_l` suffix) which accepts `_locale_t` object as an argument. Such
functions are listed in `Locale` subdirectory.

Functions which deal with `time_t` and `off_t` have explicitly-sized versions
which operate on 32-bit or 64-bit version of the type. Explicitly-sized versions
of such functions are listed in `Size` subdirectory.
