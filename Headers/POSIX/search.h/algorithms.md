# search.h | Algorithms

## Functions

```C
// lfind
void *_lfind (
  const void   *key,
  const void   *base,
  unsigned int *num,
  unsigned int  width,
  int (__cdecl *compare) (const void *, const void *)
);

// lsearch
void *_lsearch (
  const void   *key,
  void         *base,
  unsigned int *num,
  unsigned int  width,
  int (__cdecl *compare) (const void *, const void *)
);
```

Microsoft Documentation:

- [\_lfind](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/lfind)
- [\_lsearch](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/lsearch)
