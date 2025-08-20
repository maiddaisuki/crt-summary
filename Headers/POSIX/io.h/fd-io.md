# io.h | I/O on File Descriptors

## Functions

```C
// read
int _read (
  int      fd,
  void    *buffer,
  unsigned count
);

// write
int _write (
  int      fd,
  void    *buffer,
  unsigned count
);

// tell
long _tell (
  int fd
);

// lseek
long _lseek (
  int  fd,
  long offset,
  int  origin
);
```

Microsoft Documentation:

- [\_read](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/read)
- [\_write](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/write)
- [\_tell](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tell-telli64)
- [\_lseek](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/lseek-lseeki64)
