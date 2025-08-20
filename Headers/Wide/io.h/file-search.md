# io.h | File Search

## Functions

```C
intptr_t _wfindfirst (
  const wchar_t       *wildcard,
  struct _wfinddata_t *fileinfo
);

int _wfindnext (
  intptr_t             handle,
  struct _wfinddata_t *fileinfo
);
```

Microsoft Documentation:

- [\_wfindfirst](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/findfirst-functions)
- [\_wfindnext](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/findnext-functions)
