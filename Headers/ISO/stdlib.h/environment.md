# stdlib.h | Environment

## Functions

```C
char *getenv (
  const char *varname
);

// Annex-K
errno_t *getenv_s (
  size_t     *ret,
  char       *buffer,
  rsize_t     size
  const char *varname
);
```

Microsoft Documentation:

- [getenv](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getenv-wgetenv)
- [getenv_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getenv-s-wgetenv-s)
