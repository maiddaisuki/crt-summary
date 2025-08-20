# stdlib.h | Environment

## Functions

```C
errno_t _putenv_s (
  const char *varname,
  const char *value
);

errno_t _dupenv_s (
  char      **buffer,
  size_t     *size,
  const char *varname
);
```

Microsoft Documentation:

- [\_putenv_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/putenv-s-wputenv-s)
- [\_dupenv_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/dupenv-s-wdupenv-s)

## Macro Constants

```C
// Declared in stdio.h
#define _MAX_ENV
```

Microsoft Documentation:

- [\_MAX_ENV](https://learn.microsoft.com/en-us/cpp/c-runtime-library/max-env)
