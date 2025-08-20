# math.h | Floating-Point Exceptions

## Types

```C
struct _exception {
  int    type;
  char  *name;
  double arg1;
  double arg2;
  double retval;
}
```

## Functions

```C
int _matherr (
  struct _exception *except
);
```

Microsoft Documentation:

- [\_matherr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/matherr)

## Macro Constants

```C
// `_exception.type`
#define _DOMAIN
#define _SING
#define _OVERFLOW
#define _UNDERFLOW
#define _PLOSS
#define _TLOSS
```
