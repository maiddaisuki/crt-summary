# malloc.h | Memory Allocation

## Functions

```C
void *_recalloc (
  void  *address,
  size_t count,
  size_t size
);

size_t _expand (
  void  *address,
  size_t size
);

size_t _msize (
  void *address
);
```

Microsoft Documentation:

- [\_recalloc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/recalloc?)
- [\_expand](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/expand)
- [\_msize](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/msize)

## Macro Constants

```C
#define _HEAP_MAXREQ
```

Microsoft Documentation:

- [\_HEAP_MAXREQ](https://learn.microsoft.com/en-us/cpp/c-runtime-library/heap-maxreq)
