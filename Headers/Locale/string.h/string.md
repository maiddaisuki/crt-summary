# string.h | String Routines

## Functions

```C
int _stricmp_l (
  const char *string1,
  const char *string2,
  _locale_t   locale
);

int _strnicmp_l (
  const char *string1,
  const char *string2,
  size_t      count,
  _locale_t   locale
);

int _strcoll_l (
  const char *string1,
  const char *string2,
  _locale_t   locale
);

int _strncoll_l (
  const char *string1,
  const char *string2,
  size_t      count,
  _locale_t   locale
);

int _stricoll_l (
  const char *string1,
  const char *string2,
  _locale_t   locale
);

int _strnicoll_l (
  const char *string1,
  const char *string2,
  size_t      count,
  _locale_t   locale
);

size_t _strxfrm_l (
  char       *dest,
  const char *src,
  size_t      count,
  _locale_t   locale
);

char *_strlwr_l (
  char     *str,
  _locale_t locale
);

errno_t _strlwr_s_l (
  char     *str,
  size_t    count,
  _locale_t locale
);

char *_strupr_l (
  char     *str,
  _locale_t locale
);

errno_t _strupr_s_l (
  char     *str,
  size_t    count,
  _locale_t locale
);
```

Microsoft Documentation:

- [\_stricmp_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/stricmp-wcsicmp-mbsicmp-stricmp-l-wcsicmp-l-mbsicmp-l)
- [\_strnicmp_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnicmp-wcsnicmp-mbsnicmp-strnicmp-l-wcsnicmp-l-mbsnicmp-l)
- [\_strcoll_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcoll-wcscoll-mbscoll-strcoll-l-wcscoll-l-mbscoll-l)
- [\_strncoll_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncoll-wcsncoll-mbsncoll-strncoll-l-wcsncoll-l-mbsncoll-l)
- [\_stricoll_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/stricoll-wcsicoll-mbsicoll-stricoll-l-wcsicoll-l-mbsicoll-l)
- [\_strnicoll_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnicoll-wcsnicoll-mbsnicoll-strnicoll-l-wcsnicoll-l-mbsnicoll-l)
- [\_strxfrm_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strxfrm-wcsxfrm-strxfrm-l-wcsxfrm-l)
- [\_strlwr_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strlwr-wcslwr-mbslwr-strlwr-l-wcslwr-l-mbslwr-l)
- [\_strlwr_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strlwr-s-strlwr-s-l-mbslwr-s-mbslwr-s-l-wcslwr-s-wcslwr-s-l)
- [\_strupr_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strupr-strupr-l-mbsupr-mbsupr-l-wcsupr-l-wcsupr)
- [\_strupr_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strupr-s-strupr-s-l-mbsupr-s-mbsupr-s-l-wcsupr-s-wcsupr-s-l)
