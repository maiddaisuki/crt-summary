# string.h | String Routines

## Functions

```C
size_t strlen (
  const char *str
);

// Annex-K
size_t strnlen_s (
  const char *str,
  size_t      count
);

char *strcpy (
  char       *dest,
  const char *src
);

// Annex-K
errno_t strcpy_s (
  char       *dest,
  rsize_t     size,
  const char *src
)

char *strncpy (
  char       *dest,
  const char *src,
  size_t      count
);

// Annex-K
errno_t strncpy_s (
  char       *dest,
  rsize_t     size,
  const char *src,
  rsize_t     count
);

char *strcat (
  char       *dest,
  const char *src
);

// Annex-K
errno_t strcat_s (
  char       *dest,
  rsize_t     size,
  const char *src
)

char *strncat (
  char       *dest,
  const char *src,
  size_t      count
);

// Annex-K
errno_t strncat_s (
  char       *dest,
  rsize_t     size,
  const char *src,
  rsize_t     count
);

int strcmp (
  const char *string1,
  const char *string2
);

int strncmp (
  const char *string1,
  const char *string2,
  size_t      count
);

int strcoll (
  const char *string1,
  const char *string2
);

size_t strxfrm (
  char       *dest,
  const char *src,
  size_t      count
);

char *strchr (
  const char *string,
  int         c
);

char *strrchr (
  const char *string,
  int         c
);

char *strstr (
  const char *string,
  const char *substring
);

char *strpbrk (
  const char *string,
  const char *set
);

size_t strspn (
  const char *string,
  const char *set
);

size_t strcspn (
  const char *string,
  const char *set
);

char *strtok (
  char       *str,
  const char *delim
);

char *strtok_s (
  char       *str,
  const char *delim,
  char      **saveptr
);
```

Microsoft Documentation:

- [strlen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strlen-wcslen-mbslen-mbslen-l-mbstrlen-mbstrlen-l)
- [strnlen_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnlen-strnlen-s)
- [strcpy](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcpy-wcscpy-mbscpy)
- [strcpy_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcpy-s-wcscpy-s-mbscpy-s)
- [strncpy](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncpy-strncpy-l-wcsncpy-wcsncpy-l-mbsncpy-mbsncpy-l)
- [strncpy_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncpy-s-strncpy-s-l-wcsncpy-s-wcsncpy-s-l-mbsncpy-s-mbsncpy-s-l)
- [strcat](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcat-wcscat-mbscat)
- [strcat_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcat-s-wcscat-s-mbscat-s)
- [strncat](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncat-strncat-l-wcsncat-wcsncat-l-mbsncat-mbsncat-l)
- [strncat_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncat-s-strncat-s-l-wcsncat-s-wcsncat-s-l-mbsncat-s-mbsncat-s-l)
- [strcmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcmp-wcscmp-mbscmp)
- [strncmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncmp-wcsncmp-mbsncmp-mbsncmp-l)
- [strcoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcoll-wcscoll-mbscoll-strcoll-l-wcscoll-l-mbscoll-l)
- [strxfrm](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strxfrm-wcsxfrm-strxfrm-l-wcsxfrm-l)
- [strchr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strchr-wcschr-mbschr-mbschr-l)
- [strrchr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strrchr-wcsrchr-mbsrchr-mbsrchr-l)
- [strstr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strstr-wcsstr-mbsstr-mbsstr-l)
- [strpbrk](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strpbrk-wcspbrk-mbspbrk-mbspbrk-l)
- [strspn](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strspn-wcsspn-mbsspn-mbsspn-l)
- [strcspn](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcspn-wcscspn-mbscspn-mbscspn-l)
- [strtok](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtok-strtok-l-wcstok-wcstok-l-mbstok-mbstok-l)
- [strtok_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtok-s-strtok-s-l-wcstok-s-wcstok-s-l-mbstok-s-mbstok-s-l)
