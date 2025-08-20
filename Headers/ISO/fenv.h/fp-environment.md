# fenv.h | Floating-Point Environment

## Types

```C
typedef /**/ fenv_t;
```

## Functions

```C
int fegetenv (
  fenv_t *env
);

int fesetenv (
  const fenv_t *env
);

int feholdexcept (
  fenv_t *env
);

int feupdateenv (
  const fenv_t *env
);
```

Microsoft Documentation:

- [fegetenv](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fegetenv)
- [fesetenv](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fesetenv1)
- [feholdexcept](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/feholdexcept2)
- [feupdateenv](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/feupdateenv)

## Macro Constants

```C
#define FE_DFL_ENV
```
