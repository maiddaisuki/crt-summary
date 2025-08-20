# time.h | Time Formatting

## Functions

```C
size_t _strftime_l (
  char            *buffer,
  size_t           size,
  const char      *format,
  const struct tm *tm,
  _locale_t        locale
);

size_t _wcsftime_l (
  wchar_t         *buffer,
  size_t           size,
  const wchar_t   *format,
  const struct tm *tm,
  _locale_t        locale
);
```

Microsoft Documentation:

- [\_strftime_l, \_wcsftime_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strftime-wcsftime-strftime-l-wcsftime-l)
