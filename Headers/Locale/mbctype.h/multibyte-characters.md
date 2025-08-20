# mbctype.h | Multibyte Characters

## Functions

```C
void _mbccpy_l (
  unsigned char       *dest,
  const unsigned char *src,
  _locale_t            locale
);

errno_t _mbccpy_s_l (
  unsigned char       *dest,
  size_t               size,
  int                 *copied,
  const unsigned char *src,
  _locale_t            locale
);
```

Microsoft Documentation:

- [\_mbccpy_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbccpy-mbccpy-l)
- [\_mbccpy_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbccpy-s-mbccpy-s-l)
