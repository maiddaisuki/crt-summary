# wchar.h | Error Messages

## Functions

```C
wchar_t *_wcserror (
  int errno
);

errno_t _wcserror_s (
  const wchar_t *buffer,
  size_t         size,
  int            errno
);

wchar_t *__wcserror (
  const wchar_t *msg
);

errno_t __wcserror_s (
  const wchar_t *buffer,
  size_t         size,
  const wchar_t *msg
);
```

Microsoft Documentation:

- [\_wcserror, \_\_wcserror](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strerror-strerror-wcserror-wcserror)
- [\_wcserror_s, \_\_wcserror_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strerror-s-strerror-s-wcserror-s-wcserror-s)
