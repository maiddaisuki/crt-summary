# math.h | Floating-Point Numbers

## Types

```C
typedef /* float-type */ float_t;
typedef /* float-type */ double_t;
```

## Macro Constants

```C
#define HUGE_VAL

#define math_errorhandling

// `math_errorhandling` bits
#define MATH_ERRNO
#define MATH_ERREXCEPT

// Return value of `ilogb[f|l]`
#define FP_ILOGB0
#define FP_ILOGBNAN

/**
 * C99
 */

#define HUGE_VALF
#define HUGE_VALL

#define NAN
#define INFINITY
```

Microsoft Documentation:

- [HUGE_VALF, HUGE_VAL, HUGE_VALL](https://learn.microsoft.com/en-us/cpp/c-runtime-library/huge-val-huge)
