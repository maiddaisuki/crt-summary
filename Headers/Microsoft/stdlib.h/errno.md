# stdlib.h | errno

## Global Variables

```C
int    _sys_nerr;
char **_sys_errlist;

int _doserrno;
```

Microsoft Documentation:

- [\_sys_nerr, \_sys_errlist, \_doserrno](https://learn.microsoft.com/en-us/cpp/c-runtime-library/errno-doserrno-sys-errlist-and-sys-nerr)

## Functions

```C
errno_t _get_errno (
  int *value
);

errno_t _set_errno (
  int value
);

errno_t _get_doserrno (
  int *value
);

errno_t _set_doserrno (
  int value
);
```

Microsoft Documentation:

- [\_get_errno](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/get-errno)
- [\_set_errno](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/set-errno)
- [\_get_doserrno](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/get-doserrno)
- [\_set_doserrno](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/set-doserrno)
