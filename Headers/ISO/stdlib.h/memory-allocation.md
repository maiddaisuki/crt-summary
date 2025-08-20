# stdlib.h | Memory Allocation

CRT does not implement `aligned_alloc` function added in C11.

## Functions

These functions are also declared in `malloc.h`.

```C
void *malloc (
  size_t size
);

void *realloc (
  void  *address,
  size_t size
);

void *calloc (
  size_t count,
  size_t size
);

void free (
  void *address
);
```

Microsoft Documentation:

- [malloc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/malloc)
- [realloc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/realloc)
- [calloc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/calloc)
- [free](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/free)
