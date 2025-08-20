# float.h | Classification of Floating-Point Numbers

## Functions

```C
int _fpclass (double x);
int _finite (double x);
int _isnan (double x);

/**
 * Available only on x64 platforms.
 **/
int _fpclassf (float x);
```

Microsoft Documentation:

- [\_fpclass[f]](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fpclass-fpclassf)
- [\_finite](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/finite-finitef)
- [\_isnan](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isnan-isnan-isnanf)

## Macro Constants

```C
// return value of `_fpclass[f]`
#define _FPCLASS_SNAN
#define _FPCLASS_QNAN
#define _FPCLASS_NINF
#define _FPCLASS_PINF
#define _FPCLASS_NN
#define _FPCLASS_ND
#define _FPCLASS_NZ
#define _FPCLASS_PZ
#define _FPCLASS_PD
#define _FPCLASS_PN
```
