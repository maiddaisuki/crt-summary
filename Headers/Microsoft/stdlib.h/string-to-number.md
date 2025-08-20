# stdlib.h | String-to-Number

## Functions

```C
__int64 _strtoi64 (
  const char *str,
  char      **end,
  int         base
);

unsigned __int64 _strtoui64 (
  const char *str,
  char      **end,
  int         base
);

__int64 _atoi64 (
  const char *str
);

int _atoflt (
  _CRT_FLOAT *value,
  char       *str
);

int _atodbl (
  _CRT_DOUBLE *value,
  char        *str
);

int _atoldbl (
  _CRT_LDOUBLE *value,
  char         *str
);
```

Microsoft Documentation:

- [\_strtoi64](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoi64-wcstoi64-strtoi64-l-wcstoi64-l)
- [\_strtoui64](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoui64-wcstoui64-strtoui64-l-wcstoui64-l)
- [\_atoi64](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/atoi64-atoi64-l-wtoi64-wtoi64-l)
- [\_atoflt, \_atodbl, \_atoldbl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/atodbl-atodbl-l-atoldbl-atoldbl-l-atoflt-atoflt-l)

## See Also
