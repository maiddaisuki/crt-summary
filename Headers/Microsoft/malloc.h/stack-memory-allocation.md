# malloc.h | Stack Memory Allocation

## Functions

```C
void *_alloca (
  size_t size
);

void *_malloca (
  size_t size
);

void *_freea (
  void *memblock
);

int _resetstkoflw (void);
```

Microsoft Documentation:

- [\_alloca](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/alloca)
- [\_malloca](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/malloca)
- [\_freea](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/freea)
- [\_resetstkoflw](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/resetstkoflw)

## Macro Constants

```C
#define _ALLOCA_S_THRESHOLD
```
