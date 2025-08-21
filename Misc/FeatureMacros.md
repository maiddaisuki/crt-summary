# CRT Feature Macros

CRT-specific feature macros.

## CRT Library Features

### `_USE_32BIT_TIME_T`

UCRT's `time_t` is 64-bit by default. Define `_USE_32BIT_TIME_T` to change
`time_t` to 32-bit.

This macro cannot be used on 64-bit platforms.

### `_USE_MATH_DEFINES`

Define `_USE_MATH_DEFINES` to expose math constants defined in `math.h`:

- [Math constants](https://learn.microsoft.com/en-us/cpp/c-runtime-library/math-constants)

### `_CRT_RAND_S`

Define `_CRT_RAND_S` to expose `rand_s` function declared in `stdlib.h`:

- [rand_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/rand-s)

### `_CRT_DISABLE_PERFCRIT_LOCKS`

When `_CRT_DISABLE_PERFCRIT_LOCKS` is defined, CRT header files will map some
`stdio.h` functions like `fputc` to their unlocked counterparts such as
`fputc_nolock`.

- [Multithreaded libraries performance](https://learn.microsoft.com/en-us/cpp/c-runtime-library/multithreaded-libraries-performance)

### `_CTYPE_DISABLE_MACRO`

CRT's `ctype.h` and `wctype.h` define `is[w]*` symbols both as macros and
functions. Define `_CTYPE_DISABLE_MACRO` to force use of function versions.

- [Recommendations for choosing between functions and macros](https://learn.microsoft.com/en-us/cpp/c-runtime-library/recommendations-for-choosing-between-functions-and-macros)

### `_UNICODE` and `_MBCS`

These macros affect type-generic macros defined in `tchar.h`.

- [Using generic-text mappings](https://learn.microsoft.com/en-us/cpp/c-runtime-library/using-generic-text-mappings)

When `tchar.h` is used with `_MBCS`, the following macros can be used to further
control mapping:

- `_USE_INLINING`
- `_MB_MAP_DIRECT`

See Microsoft Documentaion for more details:

- [Using tchar.h data types with \_MBCS](https://learn.microsoft.com/en-us/cpp/c-runtime-library/using-tchar-h-data-types-with-mbcs)

### `_CONST_RETURN`

CRT header files define `_CRT_CONST_CORRECT_OVERLOADS` when they provide
template overloads for functions declared in `string.h`.

Define `_CONST_RETURN` to change behavior of those template overloads.

See `Remarks` section in documentaion for `memchr` or similar functions:

- <https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/memchr-wmemchr>

## CRT Compatibility Features

### `_CRT_NON_CONFORMING_SWPRINTFS`

Define `_CRT_NON_CONFORMING_SWPRINTFS` to expose and use Microsoft-specific
non-conforming version of `swprintf`:

- [swprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sprintf-sprintf-l-swprintf-swprintf-l-swprintf-l)

### `_CRT_NON_CONFORMING_WCSTOK`

Define `_CRT_NON_CONFORMING_WCSTOK` to expose and use Microsoft-specific
non-conforming version of `wcstok`:

- [wcstok](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtok-strtok-l-wcstok-wcstok-l-mbstok-mbstok-l)

### `_CRT_NONSTDC_NO_WARNINGS`

CRT header files deprecate non-standard names like `open` suggesting to use
names like `_open` instead.

By default, CRT headers issue deprecation warning when such non-standard names
are used. Define `_CRT_NONSTDC_NO_WARNINGS` to suppress the warning message.

- [Compatibility](https://learn.microsoft.com/en-us/cpp/c-runtime-library/compatibility)

### `_CRT_DECLARE_NONSTDC_NAMES`

When cl.exe's `/std:c{11|17}` and `/Zc:__STDC__` options are used, Microsoft
header files do not expose non-standard names like `open`.

Define `_CRT_DECLARE_NONSTDC_NAMES` before including any header file to force
header files to expose non-standard names.

- [/std](https://learn.microsoft.com/en-us/cpp/build/reference/std-specify-language-standard-version)
- [/Zc:\_\_STDC\_\_](https://learn.microsoft.com/en-us/cpp/build/reference/zc-stdc)
- [Compatibility](https://learn.microsoft.com/en-us/cpp/c-runtime-library/compatibility)

## CRT Debug Features

### `_DEBUG`

This macro is defined when building against debug version of CRT with
`cl.exe`'s option `/MDd` or `/MTd`.

- [/MDd, /MTd](https://learn.microsoft.com/en-us/cpp/build/reference/md-mt-ld-use-run-time-library)
- [\_DEBUG](https://learn.microsoft.com/en-us/cpp/c-runtime-library/debug)

### `_CRTDBG_MAP_ALLOC`

When this macro is defined and `_DEBUG` is also defined, `crtdbg.h` will map
memory allocation functions to their debug equivalents.

- [Debug versions of heap allocation functions](https://learn.microsoft.com/en-us/cpp/c-runtime-library/debug-versions-of-heap-allocation-functions)

## CRT Security Features

Related Microsoft Documentation:

- [Security Features in the CRT](https://learn.microsoft.com/en-us/cpp/c-runtime-library/security-features-in-the-crt)

### `_CRT_SECURE_NO_WARNINGS`

CRT header files deprecate functions for which a secure version
(with `_s` suffix) exists.

Define `_CRT_SECURE_NO_WARNINGS` to suppress the warning message.

### `_CRT_SECURE_DEPRECATE_MEMORY`

By default, CRT header files do not deprecate `[w]memcpy` and `[w]memmove`
functions.

Define `_CRT_SECURE_DEPRECATE_MEMORY` to deprecate them.

### Secure Template Overloads

The following macros:

- `_CRT_SECURE_CPP_OVERLOAD_STANDARD_NAMES`
- `_CRT_SECURE_CPP_OVERLOAD_STANDARD_NAMES_COUNT`
- `_CRT_SECURE_CPP_OVERLOAD_SECURE_NAMES`

can be used to enable secure template overloads.

- [Secure template overloads](https://learn.microsoft.com/en-us/cpp/c-runtime-library/secure-template-overloads)
