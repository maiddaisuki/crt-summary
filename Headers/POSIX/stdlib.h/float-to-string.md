# stdlib.h | Float-to-String

## Functions

```C
// ecvt
char *_ecvt (
  double value,
  int    count,
  int   *dec,
  int   *sign
);

// fcvt
char *_fcvt (
  double value,
  int    count,
  int   *dec,
  int   *sign
);

// gcvt
char *_gcvt (
  double value,
  int    digits,
  char  *buffer
);
```

Microsoft Documentation:

- [\_ecvt](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ecvt)
- [\_fcvt](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fcvt)
- [\_gcvt](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/gcvt)

## See Also
