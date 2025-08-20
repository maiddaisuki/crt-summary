# io.h | Filesystem

## Functions

```C
// umask
int _umask (
  int mask
);

// access
int _access (
  const char *filename,
  int         mode
);

// chmod
int _chmod (
  const char *filename,
  int         mode
);

// unlink
int _unlink (
  const char *filename
);
```

Microsoft Documentation:

- [\_umask](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/umask)
- [\_access](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/access-waccess)
- [\_chmod](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/chmod-wchmod)
- [\_unlink](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/unlink-wunlink)
