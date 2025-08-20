# malloc.h | Aligned Memory Allocation

## Functions

```C
void *_aligned_malloc (
  size_t size,
  size_t alignment
);

void *_aligned_offset_malloc (
  size_t size,
  size_t alignment,
  size_t offset
);

void *_aligned_realloc (
  void  *address,
  size_t size,
  size_t alignment
);

void *_aligned_offset_realloc (
  void  *address,
  size_t size,
  size_t alignment,
  size_t offset
);

void *_aligned_recalloc (
  void  *address,
  size_t num,
  size_t size,
  size_t alignment
);

void *_aligned_offset_recalloc (
  void  *address,
  size_t num,
  size_t size,
  size_t alignment,
  size_t offset
);

void _aligned_free (
  void *address
);

size_t _aligned_msize (
  void  *address,
  size_t alignment,
  size_t offset
);
```

Microsoft Documentation:

- [\_aligned_malloc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-malloc)
- [\_aligned_offset_malloc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-offset-malloc)
- [\_aligned_realloc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-realloc)
- [\_aligned_offset_realloc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-offset-realloc)
- [\_aligned_recalloc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-recalloc)
- [\_aligned_offset_recalloc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-offset-recalloc)
- [\_aligned_free](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-free)
- [\_aligned_msize](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-msize)
