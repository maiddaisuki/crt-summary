# wchar.h | Wide Character Strings

## Functions

```C
size_t wcslen (
  const wchar_t *str
);

// Annex-K
size_t wcsnlen_s (
  const wchar_t *str,
  size_t         count
);

wchar_t *wcscpy (
  wchar_t       *dest,
  const wchar_t *src
);

// Annex-K
wchar_t *wcscpy_s (
  wchar_t       *dest,
  rsize_t        size,
  const wchar_t *src
);

wchar_t *wcsncpy (
  wchar_t       *dest,
  const wchar_t *src,
  size_t         count
);

// Annex-K
wchar_t *wcsncpy_s (
  wchar_t       *dest,
  rsize_t        size,
  const wchar_t *src,
  rsize_t        count
);

wchar_t *wcscat (
  wchar_t       *dest,
  const wchar_t *src
);

// Annex-K
wchar_t *wcscat_s (
  wchar_t       *dest,
  rsize_t        size,
  const wchar_t *src
);

wchar_t *wcsncat (
  wchar_t       *dest,
  const wchar_t *src,
  size_t         count
);

// Annex-K
wchar_t *wcsncat_s (
  wchar_t       *dest,
  rsize_t        size,
  const wchar_t *src,
  rsize_t        count
);

int wcscmp (
  const wchar_t *string1,
  const wchar_t *string2
);

int wcsncmp (
  const wchar_t *string1,
  const wchar_t *string2,
  size_t size
);

int wcscoll (
  const wchar_t *string1,
  const wchar_t *string2
);

size_t wcsxfmt (
  wchar_t       *dest,
  const wchar_t *src,
  size_t         count
);

wchar_t *wcschr (
  const wchar_t *string,
  wchar_t        wc
);

wchar_t *wcsrchr (
  const wchar_t *string,
  wchar_t        wc
);

wchar_t *wcsstr (
  const wchar_t *string,
  const wchar_t *substring
);

wchar_t *wcspbrk (
  const wchar_t *string,
  const wchar_t *set
);

size_t wcsspn (
  const wchar_t *string,
  const wchar_t *set
);

size_t wcscspn (
  const wchar_t *string,
  const wchar_t *set
);

char *wcstok (
  char       *string,
  const char *delim,
  char      **saveptr
);

// Annex-K
wchar_t *wcstok_s (
  wchar_t       *string,
  const wchar_t *delim,
  wchar_t      **saveptr
);
```

Microsoft Documentation:

- [wcslen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strlen-wcslen-mbslen-mbslen-l-mbstrlen-mbstrlen-l)
- [wcsnlen_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnlen-strnlen-s)
- [wcscpy](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcpy-wcscpy-mbscpy)
- [wcscpy_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcpy-s-wcscpy-s-mbscpy-s)
- [wcsncpy](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncpy-strncpy-l-wcsncpy-wcsncpy-l-mbsncpy-mbsncpy-l)
- [wcsncpy_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncpy-s-strncpy-s-l-wcsncpy-s-wcsncpy-s-l-mbsncpy-s-mbsncpy-s-l)
- [wcscat](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcat-wcscat-mbscat)
- [wcscat_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcat-s-wcscat-s-mbscat-s)
- [wcsncat](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncat-strncat-l-wcsncat-wcsncat-l-mbsncat-mbsncat-l)
- [wcsncat_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncat-s-strncat-s-l-wcsncat-s-wcsncat-s-l-mbsncat-s-mbsncat-s-l)
- [wcscmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcmp-wcscmp-mbscmp)
- [wcsncmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncmp-wcsncmp-mbsncmp-mbsncmp-l)
- [wcscoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcoll-wcscoll-mbscoll-strcoll-l-wcscoll-l-mbscoll-l)
- [wcsxfrm](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strxfrm-wcsxfrm-strxfrm-l-wcsxfrm-l)
- [wcschr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strchr-wcschr-mbschr-mbschr-l)
- [wcsrchr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strrchr-wcsrchr-mbsrchr-mbsrchr-l)
- [wcsstr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strstr-wcsstr-mbsstr-mbsstr-l)
- [wcspbrk](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strpbrk-wcspbrk-mbspbrk-mbspbrk-l)
- [wcsspn](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strspn-wcsspn-mbsspn-mbsspn-l)
- [wcscspn](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcspn-wcscspn-mbscspn-mbscspn-l)
- [wcstok](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtok-strtok-l-wcstok-wcstok-l-mbstok-mbstok-l)
- [wcstok_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtok-s-strtok-s-l-wcstok-s-wcstok-s-l-mbstok-s-mbstok-s-l)
