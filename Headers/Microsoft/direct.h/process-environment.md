# direct.h | Process Environment

## Functions

```C
int _getdrive (void);

int _chdrive (
  int drive
);

char *_getdcwd (
  int   drive,
  char *buffer,
  int   size
);

char *_getdcwd_nolock (
  int   drive,
  char *buffer,
  int   size
);
```

Microsoft Documentation:

- [\_getdrive](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getdrive)
- [\_chdrive](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/chdrive)
- [\_getdcwd](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getdcwd-wgetdcwd)
- [\_getdcwd_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getdcwd-nolock-wgetdcwd-nolock)
