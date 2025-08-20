# wchar.h | Memory

## Functions

```C
void *wmemset (
  wchar_t *buffer,
  wchar_t  wc,
  size_t   count
);

void *wmemcpy (
  wchar_t       *dest,
  const wchar_t *src,
  size_t         count
);

// Annex-K
errno_t wmemcpy_s (
  wchar_t       *dest,
  rsize_t        destSize,
  const wchar_t *src,
  rsize_t        count
);

void *wmemmove (
  wchar_t       *dest,
  const wchar_t *src,
  size_t         count
);

// Annex-K
errno_t wmemmove_s (
  wchar_t       *dest,
  rsize_t        destSize,
  const wchar_t *src,
  rsize_t        count
);

void *wmemchar (
  const wchar_t *buffer,
  wchar_t        wc,
  size_t         count
);

int wmemcmp (
  const wchar_t *buffer1,
  const wchar_t *buffer2,
  size_t         count
);
```

Microsoft Documentation:

- [wmemset](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/memset-wmemset)
- [wmemcpy](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/memcpy-wmemcpy)
- [wmemcpy_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/memcpy-s-wmemcpy-s)
- [wmemmove](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/memmove-wmemmove)
- [wmemmove_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/memmove-s-wmemmove-s)
- [wmemchr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/memchr-wmemchr)
- [wmemcmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/memcmp-wmemcmp)
