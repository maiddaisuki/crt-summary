# wchar.h | Character Set Conversion

## Types

```C
typedef /**/ mbstate_t;
```

## Functions

```C
wint_t btowc (
  int c
);

int wctob (
  wint_t wc
);

int mbsinit (
  const mbstate_t *ps
);

size_t mbrlen (
  const char *str,
  size_t      count,
  mbstate_t  *state
);

size_t mbrtowc (
  wchar_t    *wc,
  const char *mbc,
  size_t      count,
  mbstate_t  *state
);

size_t mbsrtowcs (
  wchar_t     *wcs,
  const char **mbs,
  size_t       count,
  mbstate_t   *state
);

// Annex-K
errno_t mbsrtowcs_s (
  size_t      *retval,
  wchar_t     *wcs,
  rsize_t      size,
  const char **mbs,
  rsize_t      count,
  mbstate_t   *state
);

size_t wcrtomb (
  char          *mbc,
  const wchar_t *wc,
  mbstate_t     *state
);

// Annex-K
errno_t wcrtomb_s (
  size_t        *retval,
  char          *mbc,
  rsize_t        size,
  const wchar_t *wc,
  mbstate_t     *state
);

size_t wcsrtombs (
  char           *mbs,
  const wchar_t **wcs,
  size_t          count,
  mbstate_t      *state
);

// Annex-K
errno_t wcsrtombs_s (
  size_t         *retval,
  char           *mbs,
  rsize_t         size,
  const wchar_t **wcs,
  rsize_t         count,
  mbstate_t      *state
);
```

Microsoft Documentation:

- [btowc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/btowc)
- [wctob](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/wctob)
- [mbsinit](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsinit)
- [mbrlen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbrlen)
- [mbrtowc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbrtowc)
- [mbsrtowcs](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsrtowcs)
- [mbsrtowcs_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsrtowcs-s)
- [wcrtomb](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/wcrtomb)
- [wcrtomb_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/wcrtomb-s)
- [wcsrtombs](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/wcsrtombs?)
- [wcsrtombs_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/wcsrtombs-s)
