# wchar.h | Wide Character Strings

## Functions

```C
// Non-conformant Microsoft version
// Requires _CRT_NON_CONFORMING_WCSTOK to be exposed
wchar_t *wcstok (
  wchar_t       *wcs,
  const wchar_t *delim
);

// wcsset
wchar_t *_wcsset (
  wchar_t *wcs,
  wchar_t wc
);

errno_t _wcsset_s (
  wchar_t *wcs,
  size_t   size,
  wchar_t  wc
);

// wcsnset
wchar_t *_wcsnset (
  wchar_t *wcs,
  wchar_t  wc,
  size_t   count
);

errno_t _wcsnset_s (
  wchar_t *wcs,
  size_t   size,
  wchar_t  wc,
  size_t   count
);

// wcsicmp
int _wcsicmp (
  const wchar_t *wcs1,
  const wchar_t *wcs2
);

// wcsnicmp
int _wcsnicmp (
  const wchar_t *wcs1,
  const wchar_t *wcs2,
  size_t         count
);

int _wcsncoll (
  const wchar_t *wcs1,
  const wchar_t *wcs2,
  size_t count
);

// wcsicoll
int _wcsicoll (
  const wchar_t *wcs1,
  const wchar_t *wcs2
);

int _wcsnicoll (
  const wchar_t *wcs1,
  const wchar_t *wcs2,
  size_t count
);

// wcsrev
wchar_t *_wcsrev (
  wchar_t *wcs
);

// wcslwr
wchar_t *_wcslwr (
  wchar_t *wcs
);

wchar_t *_wcslwr_s (
  wchar_t *wcs,
  size_t   count
);

// wcsupr
wchar_t *_wcsupr (
  wchar_t *wcs
);

wchar_t *_wcsupr_s (
  wchar_t *wcs,
  size_t count
);
```

Microsoft Documentation:

- [wcstok](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtok-strtok-l-wcstok-wcstok-l-mbstok-mbstok-l)
- [\_wcsset](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strset-strset-l-wcsset-wcsset-l-mbsset-mbsset-l)
- [\_wcsset_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strset-s-strset-s-l-wcsset-s-wcsset-s-l-mbsset-s-mbsset-s-l)
- [\_wcsnset](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnset-strnset-l-wcsnset-wcsnset-l-mbsnset-mbsnset-l)
- [\_wcsnset_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnset-s-strnset-s-l-wcsnset-s-wcsnset-s-l-mbsnset-s-mbsnset-s-l)
- [\_wcsicmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/stricmp-wcsicmp-mbsicmp-stricmp-l-wcsicmp-l-mbsicmp-l)
- [\_wcsnicmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnicmp-wcsnicmp-mbsnicmp-strnicmp-l-wcsnicmp-l-mbsnicmp-l)
- [\_wcsncoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncoll-wcsncoll-mbsncoll-strncoll-l-wcsncoll-l-mbsncoll-l)
- [\_wcsicoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/stricoll-wcsicoll-mbsicoll-stricoll-l-wcsicoll-l-mbsicoll-l)
- [\_wcsnicoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnicoll-wcsnicoll-mbsnicoll-strnicoll-l-wcsnicoll-l-mbsnicoll-l)
- [\_wcsrev](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strrev-wcsrev-mbsrev-mbsrev-l)
- [\_wcslwr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strlwr-wcslwr-mbslwr-strlwr-l-wcslwr-l-mbslwr-l)
- [\_wcslwr_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strlwr-s-strlwr-s-l-mbslwr-s-mbslwr-s-l-wcslwr-s-wcslwr-s-l)
- [\_wcsupr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strupr-strupr-l-mbsupr-mbsupr-l-wcsupr-l-wcsupr)
- [\_wcsupr_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strupr-s-strupr-s-l-mbsupr-s-mbsupr-s-l-wcsupr-s-wcsupr-s-l)
