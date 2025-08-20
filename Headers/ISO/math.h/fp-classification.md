# math.h | Classification of Floating-Point Numbers

## Macros

```C
int fpclassify (x);

int isnormal (x);
int isfinite (x);
int isinf (x);
int isnan (x);
```

Microsoft Documentation:

- [fpclassify](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fpclassify)
- [isnormal](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isnormal)
- [isfinite](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/finite-finitef)
- [isinf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isinf)
- [isnan](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isnan-isnan-isnanf)

## Macro Constants

```C
// return value of `fpclassify`
#define FP_NAN
#define FP_INFINITE
#define FP_ZERO
#define FP_SUBNORMAL
#define FP_NORMAL
```
