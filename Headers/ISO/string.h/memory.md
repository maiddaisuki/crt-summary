# string.h | Memory Routines

## Functions

```C
void *memset (
  void  *buffer,
  int    c,
  size_t count
);

void *memcpy (
  void       *dest,
  const void *src,
  size_t      count
);

// Annex-K
errno_t memcpy_s (
  void       *dest,
  rsize_t     destSize
  const void *src,
  rsize_t     count
);

void *memmove (
  void       *dest,
  const void *src,
  size_t      count
);

// Annex-K
errno_t memmove_s (
  void       *dest,
  rsize_t     destSize
  const void *src,
  rsize_t     count
);

int memcmp (
  const void *buffer1,
  const void *buffer2,
  size_t      count
);

void *memchr (
  const char *buffer,
  int         c,
  size_t      count
);
```

Microsoft Documentation:

- [memset](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/memset-wmemset)
- [memcpy](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/memcpy-wmemcpy)
- [memcpy_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/memcpy-s-wmemcpy-s)
- [memmove](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/memmove-wmemmove)
- [memmove_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/memmove-s-wmemmove-s)
- [memchr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/memchr-wmemchr)
- [memcmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/memcmp-wmemcmp)
