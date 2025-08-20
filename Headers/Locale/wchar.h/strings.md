# wchar.h | Wide Character Strings

## Functions

```C
int _wcsicmp_l (
  const wchar_t *wcs1,
  const wchar_t *string2,
  _locale_t      locale
);

int _wcsnicmp_l (
  const wchar_t *wcs1,
  const wchar_t *string2,
  size_t         count,
  _locale_t      locale
);

int _wcscoll_l (
  const wchar_t *wcs1,
  const wchar_t *wcs2,
  _locale_t locale
);

int _wcsicoll_l (
  const wchar_t *wcs1,
  const wchar_t *wcs2,
  _locale_t      locale
);

int _wcsncoll_l (
  const wchar_t *wcs1,
  const wchar_t *wcs2,
  size_t         count,
  _locale_t      locale
);

int _wcsnicoll_l (
  const wchar_t *wcs1,
  const wchar_t *wcs2,
  size_t         count,
  _locale_t      locale
);

size_t _wcsxfmt_l (
  wchar_t       *dest,
  const wchar_t *src,
  size_t         count,
  _locale_t      locale
);

wchar_t *_wcslwr_l (
  wchar_t  *wcs,
  _locale_t locale
);

wchar_t *_wcslwr_s_l (
  wchar_t  *wcs,
  size_t    count,
  _locale_t locale
);

wchar_t *_wcsupr_l (
  wchar_t  *wcs,
  _locale_t locale
);

wchar_t *_wcsupr_s_l (
  wchar_t  *wcs,
  size_t    count,
  _locale_t locale
);
```

Microsoft Documentation:

- [\_wcscoll_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcoll-wcscoll-mbscoll-strcoll-l-wcscoll-l-mbscoll-l)
- [\_wcsxfrm_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strxfrm-wcsxfrm-strxfrm-l-wcsxfrm-l)
- [\_wcsicmp_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/stricmp-wcsicmp-mbsicmp-stricmp-l-wcsicmp-l-mbsicmp-l)
- [\_wcsnicmp_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnicmp-wcsnicmp-mbsnicmp-strnicmp-l-wcsnicmp-l-mbsnicmp-l)
- [\_wcsncoll_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncoll-wcsncoll-mbsncoll-strncoll-l-wcsncoll-l-mbsncoll-l)
- [\_wcsicoll_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/stricoll-wcsicoll-mbsicoll-stricoll-l-wcsicoll-l-mbsicoll-l)
- [\_wcsnicoll_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnicoll-wcsnicoll-mbsnicoll-strnicoll-l-wcsnicoll-l-mbsnicoll-l)
- [\_wcslwr_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strlwr-wcslwr-mbslwr-strlwr-l-wcslwr-l-mbslwr-l)
- [\_wcslwr_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strlwr-s-strlwr-s-l-mbslwr-s-mbslwr-s-l-wcslwr-s-wcslwr-s-l)
- [\_wcsupr_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strupr-strupr-l-mbsupr-mbsupr-l-wcsupr-l-wcsupr)
- [\_wcsupr_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strupr-s-strupr-s-l-mbsupr-s-mbsupr-s-l-wcsupr-s-wcsupr-s-l)
