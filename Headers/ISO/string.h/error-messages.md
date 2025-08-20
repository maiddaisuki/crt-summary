# string.h | Error Messages

## Functions

```C
char *strerror (
  int errno
);

errno_t strerror_s (
  char   *buffer,
  rsize_t size,
  int     errno
);
```

Microsoft Documentation:

- [strerror](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strerror-strerror-wcserror-wcserror)
- [strerror_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strerror-s-strerror-s-wcserror-s-wcserror-s)
