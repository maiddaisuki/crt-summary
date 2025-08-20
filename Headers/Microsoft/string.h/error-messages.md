# string.h | Error Messages

## Functions

```C
char *_strerror (
  const char *msg
);

errno_t _strerror_s (
  char       *buffer,
  size_t      size,
  const char *msg
);
```

Microsoft Documentation:

- [\_strerror](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strerror-strerror-wcserror-wcserror)
- [\_strerror_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strerror-s-strerror-s-wcserror-s-wcserror-s)
