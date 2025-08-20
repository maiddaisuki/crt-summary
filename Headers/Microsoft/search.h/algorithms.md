# search.h/algorithms

## Functions

```C
void *_lfind_s (
  const void   *key,
  const void   *base,
  unsigned int *num,
  unsigned int  width,
  int (__cdecl *compare) (void *, const void *, const void *),
  void         *context
);

void *_lsearch_s (
  const void   *key,
  void         *base,
  unsigned int *num,
  unsigned int  width,
  int (__cdecl *compare) (void *, const void *, const void *),
  void         *context
);
```

Microsoft Documentation:

- [\_lfind_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/lfind-s)
- [\_lsearch_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/lsearch-s)
