# stdlib.h | Process

## Functions

```C
void exit (
  int exit_status
);

int atexit (
  void (*func) (void)
);

void abort (void);

/**
 * C99
 */

void _Exit (
  int exit_status
);

/**
 * C11
 */

void quick_exit (
  int exit_status
);

int at_quick_exit (
  void (* func) (void)
);
```

Microsoft Documentation:

- [exit, \_Exit](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/exit-exit-exit)
- [atexit](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/atexit)
- [abort](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/abort)
- [quick_exit](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/quick-exit1)
- `at_quick_exit` is not documented.

## Macro Constants

```C
#define EXIT_SUCCESS
#define EXIT_FAILURE
```

- [EXIT\_\*](https://learn.microsoft.com/en-us/cpp/c-runtime-library/exit-success-exit-failure) constants.
