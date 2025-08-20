# io.h | File Descriptors

## Functions

```C
int _open_osfhandle (
  intptr_t handle,
  int      flags
);

intptr_t _get_osfhandle (
  int fd
);

// setmode
int _setmode (
  int fd,
  int mode
);

// sopen
int _sopen (
  const char *filename,
  int         oflag,
  int         shflag,
  int         mode
);

errno_t _sopen_s (
  int        *fd,
  const char *filename,
  int         oflag,
  int         shflag,
  int         mode
);
```

Microsoft Documentation:

- [\_open_osfhandle](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/open-osfhandle)
- [\_get_osfhandle](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/get-osfhandle)
- [\_setmode](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/setmode)
- [\_sopen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sopen-wsopen)
- [\_sopen_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sopen-s-wsopen-s)
