# inttypes.h

## Functions

```C
intmax_t _strtoimax_l (
  const char *str,
  char      **tail,
  int         base,
  _locale_t   locale
);

uintmax_t _strtoumax_l (
  const char *str,
  char      **tail,
  int         base,
  _locale_t   locale
);

intmax_t _wcstoimax_l (
  const wchar_t *str,
  wchar_t      **tail,
  int            base,
  _locale_t      locale
);

uintmax_t _wcstoumax_l (
  const wchar_t *str,
  wchar_t      **tail,
  int            base,
  _locale_t      locale
);
```

Microsoft Documentation:

- [\_strtoimax_l, \_wcstoimax_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoimax-strtoimax-l-wcstoimax-wcstoimax-l)
- [\_strtoumax_l, \_wcstoumax_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoumax-strtoumax-l-wcstoumax-wcstoumax-l)
