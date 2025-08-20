# io.h | Filesystem

## Functions

```C
int _waccess (
  const wchar_t *filename,
  int            mode
);

int _waccess_s (
  const wchar_t *filename,
  int            mode
);

int _wchmod (
  const wchar_t *filename,
  int            mode
);

int _wunlink (
  const wchar_t *filename
);
```

Microsoft Documentation:

- [\_waccess](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/access-waccess)
- [\_waccess_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/access-s-waccess-s)
- [\_wchmod](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/chmod-wchmod)
- [\_wunlink](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/unlink-wunlink)
