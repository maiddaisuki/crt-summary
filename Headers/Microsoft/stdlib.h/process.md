# stdlib.h | Process

## Types

```C
typedef int (* _onexit_t) (void);
typedef int (* _onexit_m_t) (void);
```

## Functions

```C
_onexit_t _onexit (
  _onexit_t func
);

_onexit_m_t _onexit_m (
  _onexit_m_t func
);

unsigned int _set_abort_behavior (
  unsigned int flags,
  unsigned int mask
);
```

Microsoft Documentation:

- [\_onexit, \_onexit_m](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/onexit-onexit-m)
- [\_set_abort_behavior](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/set-abort-behavior)

## Macro Constants

```C
// bits used with `_set_abort_behavior()`
#define _CALL_REPORTFAULT
#define _WRITE_ABORT_MSG
```
