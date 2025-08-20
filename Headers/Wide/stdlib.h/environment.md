# stdlib.h | Environment

## Global Variables

```C
wchar_t **_wenviron;
```

Microsoft Documentation:

- [\_wenviron](https://learn.microsoft.com/en-us/cpp/c-runtime-library/environ-wenviron)

## Functions

```C
wchar_t *_wgetenv (
  const wchar_t *varname
);

errno_t *_wgetenv_s (
  size_t        *ret,
  wchar_t       *buffer,
  size_t         size,
  const wchar_t *varname
);

int _wputenv (
  const wchar_t *string
);

errno_t _wputenv_s (
  const wchar_t *varname,
  const wchar_t *value
);

errno_t _wdupenv_s (
  wchar_t      **buffer,
  size_t        *size,
  const wchar_t *varname
);

```

Microsoft Documentation:

- [\_wgetenv](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getenv-wgetenv)
- [\_wgetenv_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getenv-s-wgetenv-s)
- [\_wputenv](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/putenv-wputenv)
- [\_wputenv_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/putenv-s-wputenv-s)
- [\_wdupenv_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/dupenv-s-wdupenv-s)
