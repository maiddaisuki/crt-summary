# stdlib.h | Character Set Conversion

## Functions

```C
int _mblen_l (
  const char *mbs,
  size_t      size,
  _locale_t   locale
);

int _mbtowc_l (
  wchar_t    *wc,
  const char *mbc,
  size_t     count,
  _locale_t  locale
);

int _wctomb_l (
  char     *mbc,
  wchar_t   wc,
  _locale_t locale
);

errno_t _wctomb_s_l (
  int      *ret,
  char     *mbc,
  size_t    size,
  wchar_t   wc,
  _locale_t locale
);

size_t _mbstowcs_l (
  wchar_t    *wcs,
  const char *mbs,
  size_t      count,
  _locale_t   locale
);

errno_t _mbstowcs_s_l (
  size_t     *ret,
  wchar_t    *wcs,
  size_t      size,
  const char *mbs,
  size_t      count,
  _locale_t   locale
);

size_t _wcstombs_l (
  char          *mbs,
  const wchar_t *wcs,
  size_t         count,
  _locale_t      locale
);

errno_t _wcstombs_s_l (
  size_t        *ret,
  char          *mbs,
  size_t         size,
  const wchar_t *wcs,
  size_t         count,
  _locale_t      locale
);
```

Microsoft Documentation:

- [\_mblen_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbclen-mblen-mblen-l)
- [\_mbtowc_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbtowc-mbtowc-l)
- [\_mbstowcs_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbstowcs-mbstowcs-l)
- [\_mbstowcs_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbstowcs-s-mbstowcs-s-l)
- [\_wctomb_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/wctomb-wctomb-l)
- [\_wctomb_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/wctomb-s-wctomb-s-l)
- [\_wcstombs_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/wcstombs-wcstombs-l)
- [\_wcstombs_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/wcstombs-s-wcstombs-s-l)
