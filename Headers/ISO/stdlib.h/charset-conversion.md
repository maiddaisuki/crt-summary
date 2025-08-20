# stdlib.h | Character Set Conversion

## Functions

```C
int mblen (
  const char *mbs,
  size_t      count
);

int mbtowc (
  wchar_t    *wc,
  const char *mbc,
  size_t      count
);

int wctomb (
  char   *mbc,
  wchar_t wchar
);

// Annex-K
errno_t wctomb_s (
  int    *ret,
  char   *mbc,
  rsize_t size,
  wchar_t wchar
);

size_t mbstowcs (
  wchar_t    *wcs,
  const char *mbs,
  size_t      count
);

// Annex-K
errno_t mbstowcs_s (
  size_t     *ret,
  wchar_t    *wcs,
  rsize_t     size,
  const char *mbs,
  rsize_t     count
);

size_t wcstombs (
  char          *mbs,
  const wchar_t *wcs,
  size_t         count
);

// Annex-K
errno_t wcstombs_s (
  size_t        *ret,
  char          *mbs,
  rsize_t        size,
  const wchar_t *wcs,
  rsize_t        count
);
```

Microsoft Documentation:

- [mblen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbclen-mblen-mblen-l)
- [mbtowc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbtowc-mbtowc-l)
- [mbstowcs](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbstowcs-mbstowcs-l)
- [mbstowcs_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbstowcs-s-mbstowcs-s-l)
- [wctomb](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/wctomb-wctomb-l)
- [wctomb_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/wctomb-s-wctomb-s-l)
- [wcstombs](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/wcstombs-wcstombs-l)
- [wcstombs_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/wcstombs-s-wcstombs-s-l)

## Macro Constants

```C
#define MB_CUR_MAX
```

Microsoft Documentation:

- [MB_CUR_MAX](https://learn.microsoft.com/en-us/cpp/c-runtime-library/mb-cur-max)
