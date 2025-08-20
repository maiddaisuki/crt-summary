# fenv.h | Floating-Point Exceptions

## Types

```C
typedef /**/ fexcept_t;
```

## Functions

```C
int fetestexcept (
  int exceptions
);

int feclearexcept (
  int exceptions
);

int feraiseexcept (
  int exceptions
);

int fegetexceptflag (
  fexcept_t *status,
  int        exceptions
);

int fesetexceptflag (
  const fexcept_t *status,
  int              exceptions
);
```

Microsoft Documentation:

- [fetestexcept](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fetestexcept1)
- [feclearexcept](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/feclearexcept1)
- [feraiseexcept](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/feraiseexcept)
- [fegetexceptflag](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fegetexceptflag2)
- [fesetexceptflag](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fesetexceptflag2)

## Macro Constants

```C
// `exceptions` bits
#define FE_DIVBYZERO
#define FE_INEXACT
#define FE_INVALID
#define FE_OVERFLOW
#define FE_UNDERFLOW

#define FE_ALL_EXCEPT
```
