# io.h | Filesystem

## Functions

```C
errno_t _umask_s (
  int  mask,
  int *oldmode
);

int _access_s (
  const char *filename,
  int         mode
);
```

Microsoft Documentation:

- [\_umask_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/umask-s)
- [\_access_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/access-s-waccess-s)
