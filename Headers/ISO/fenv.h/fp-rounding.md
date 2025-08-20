# fenv.h | Floating-Point Rounding Mode

## Functions

```C
int fegetround (void);

int fesetround (
  int mode
);
```

Microsoft Documentation:

- [fegetround, fesetround](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fegetround-fesetround2)

## Macro Constants

```C
// `mode` argument to `fesetround`
#define FE_TONEAREST
#define FE_DOWNWARD
#define FE_TOWARDZERO
#define FE_UPWARD
```
