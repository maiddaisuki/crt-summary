# errno.h

## Types

```C
// Annex-K
typedef int errno_t;
```

## Global Variables

```C
int errno;
```

Microsoft Documentation:

- [errno](https://learn.microsoft.com/en-us/cpp/c-runtime-library/errno-doserrno-sys-errlist-and-sys-nerr)

## Macro Constants

```C
#define EDOM
#define ERANGE
/* C95 */
#define EILSEQ
```

See Microsoft Documentation for full list of `errno` values supported by CRT:

- [errno Constants](https://learn.microsoft.com/en-us/cpp/c-runtime-library/errno-constants)
