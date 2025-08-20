# stdlib.h | Float-to-String

## Functions

```C
errno_t *_ecvt_s (
  char  *buffer,
  size_t size,
  double value,
  int    count,
  int   *dec,
  int   *sign
);

errno_t *_fcvt_s (
  char  *buffer,
  size_t size,
  double value,
  int    count,
  int   *dec,
  int   *sign
);

errno_t *_gcvt_s (
  char  *buffer,
  size_t size,
  double value,
  int    digits,
);
```

Microsoft Documentation:

- [\_ecvt_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ecvt-s)
- [\_fcvt_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fcvt-s)
- [\_gcvt_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/gcvt-s)

## Macro Constants

```C
#define _CVTBUFSIZE
```
