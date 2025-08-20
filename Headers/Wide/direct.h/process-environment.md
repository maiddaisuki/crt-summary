# direct.h/process-environment

## Functions

```C
int _wchdir (
  const wchar_t *dirname
);

wchar_t *_wgetcwd (
  wchar_t *buffer,
  int      size
);

wchar_t *_wgetcwd (
  int      drive,
  wchar_t *buffer,
  int      size
);

wchar_t *_wgetdcwd_nolock (
  int      drive,
  wchar_t *buffer,
  int      size
);
```

Microsoft Documentation:

- [\_wchdir](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/chdir-wchdir)
- [\_wgetcwd](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getcwd-wgetcwd)
- [\_wgetdcwd](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getdcwd-wgetdcwd)
- [\_wgetdcwd_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getdcwd-nolock-wgetdcwd-nolock)
