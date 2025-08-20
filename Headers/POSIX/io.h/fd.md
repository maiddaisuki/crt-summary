# io.h | File Descriptors

## Functions

```C
// open
int _open (
  const char *filename,
  int         oflags,
  int         mode
);

// creat
int _creat (
  const char *filename,
  int         mode
);

// close
int _close (
  int fd
);

int _pipe (
  int         *fds,
  unsigned int psize,
  int          mode
);

// dup
int _dup (
  int fd
);

// dup2
int _dup2 (
  int old,
  int new
);

// isatty
int _isatty (
  int fd
);
```

Microsoft Documentation:

- [\_open](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/open-wopen)
- [\_creat](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/creat-wcreat)
- [\_close](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/close)
- [\_pipe](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/pipe?)
- [\_dup, \_dup2](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/dup-dup2)
- [\_isatty](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isatty)
