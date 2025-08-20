# malloc.h | Heap Routines

## Types

```C
_HEAPINFO {
  int    *_pentry;
  size_t  _size;
  int     _useflag;
}
```

## Functions

```C
intptr_t _get_heap_handle (void);

int _heapchk (void);
int _heapmin (void);

int _heapwalk (
  _HEAPINFO *info
);

/**
 * No longer provided by CRT.
 */
int _heapset (
  unsigned int fill
);

/**
 * No longer provided by CRT.
 */
int _heapadd (
  void  *address,
  size_t size
);
```

Microsoft Documentation:

- [\_get_heap_handle](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/get-heap-handle)
- [\_heapchk](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/heapchk)
- [\_heapmin](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/heapmin)
- [\_heapwalk](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/heapwalk)
- [\_heapset](https://learn.microsoft.com/en-us/cpp/c-runtime-library/heapadd)
- [\_heapadd](https://learn.microsoft.com/en-us/cpp/c-runtime-library/heapset)

## Macro Constants

```C
// `_HEAPINFO._useflag` values
#define _FREEENTRY
#define _USEDENTRY

// Return Values
#define _HEAPOK
#define _HEAPEMPTY
#define _HEAPEND
#define _HEAPBADBEGIN
#define _HEAPBADNODE
#define _HEAPBADPTR
```

Microsoft Documentation:

- [HEAP\*](https://learn.microsoft.com/en-us/cpp/c-runtime-library/heap-constants) constants.
