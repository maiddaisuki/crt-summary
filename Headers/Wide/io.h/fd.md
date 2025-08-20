# io.h | File Descriptors

## Functions

```C
int _wopen (
  const wchar_t *filename,
  int            oflags,
  int            mode
);

int _wcreat (
  const wchar_t *filename,
  int            mode
);

int _wsopen (
  const wchar_t *filename,
  int            oflag,
  int            shflag,
  int            mode
);

errno_t _wsopen_s (
  int           *fd,
  const wchar_t *filename,
  int            oflag,
  int            shflag,
  int            mode
);
```

Microsoft Documentation:

- [\_wopen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/open-wopen)
- [\_wcreat](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/creat-wcreat)
- [\_wsopen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sopen-wsopen)
- [\_wsopen_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sopen-s-wsopen-s)
