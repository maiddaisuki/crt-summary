# string.h | String Routines

## Functions

```C
// strset
char *_strset (
  char *str,
  int   c
);

errno_t _strset_s (
  char  *str,
  size_t size,
  int    c
);

char *_strnset (
  char  *str,
  int    c,
  size_t count
);

errno_t _strnset_s (
  char  *str,
  size_t size,
  int    c,
  size_t count
);

// strcmpi, stricmp
int _stricmp (
  const char *string1,
  const char *string2
);

// strnicmp
int _strnicmp (
  const char *string1,
  const char *string2,
  size_t      count
);

int _strncoll (
  const char *string1,
  const char *string2,
  size_t      count
);

int _stricoll (
  const char *string1,
  const char *string2
);

int _strnicoll (
  const char *string1,
  const char *string2,
  size_t      count
);

// strrev
char *_strrev (
  char *str
);

// strlwr
char *_strlwr (
  char *str
);

errno_t _strlwr_s (
  char  *str,
  size_t count
);

// strupr
char *_strupr (
  char *str
);

errno_t _strupr_s (
  char  *str,
  size_t count
);
```

Microsoft Documentation:

- [\_strset](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strset-strset-l-wcsset-wcsset-l-mbsset-mbsset-l)
- [\_strset_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strset-s-strset-s-l-wcsset-s-wcsset-s-l-mbsset-s-mbsset-s-l)
- [\_strnset](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnset-strnset-l-wcsnset-wcsnset-l-mbsnset-mbsnset-l)
- [\_strnset_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnset-s-strnset-s-l-wcsnset-s-wcsnset-s-l-mbsnset-s-mbsnset-s-l)
- [\_stricmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/stricmp-wcsicmp-mbsicmp-stricmp-l-wcsicmp-l-mbsicmp-l)
- [\_strnicmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnicmp-wcsnicmp-mbsnicmp-strnicmp-l-wcsnicmp-l-mbsnicmp-l)
- [\_strncoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncoll-wcsncoll-mbsncoll-strncoll-l-wcsncoll-l-mbsncoll-l)
- [\_stricoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/stricoll-wcsicoll-mbsicoll-stricoll-l-wcsicoll-l-mbsicoll-l)
- [\_strnicoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnicoll-wcsnicoll-mbsnicoll-strnicoll-l-wcsnicoll-l-mbsnicoll-l)
- [\_strrev](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strrev-wcsrev-mbsrev-mbsrev-l)
- [\_strlwr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strlwr-wcslwr-mbslwr-strlwr-l-wcslwr-l-mbslwr-l)
- [\_strlwr_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strlwr-s-strlwr-s-l-mbslwr-s-mbslwr-s-l-wcslwr-s-wcslwr-s-l)
- [\_strupr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strupr-strupr-l-mbsupr-mbsupr-l-wcsupr-l-wcsupr)
- [\_strupr_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strupr-s-strupr-s-l-mbsupr-s-mbsupr-s-l-wcsupr-s-wcsupr-s-l)
