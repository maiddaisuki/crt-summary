# stdlib.h | Algorithms

## Functions

These functions are also declared in `search.h`.

```C
void qsort (
  void  *base,
  size_t count,
  size_t size,
  int    (__cdecl *compare) (const void *, const void *)
);

// Annex-K
void qsort_s (
  void   *base,
  rsize_t count,
  rsize_t size,
  int     (__cdecl *compare) (void *, const void *, const void *),
  void   *context
);

void *bsearch (
  const void *key,
  const void *base,
  size_t      count,
  size_t      size,
  int         (__cdecl *compare) (const void *, const void *)
);

// Annex-K
void *bsearch_s (
  const void *key,
  const void *base,
  rsize_t    count,
  rsize_t    size,
  int        (__cdecl *compare) (void *, const void *, const void *),
  void      *context
);
```

Microsoft Documentation:

- [qsort](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/qsort)
- [qsort_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/qsort-s)
- [bsearch](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/bsearch)
- [bsearch_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/bsearch-s)
