# new.h

## Types

```C
typedef void (__cdecl *_PNH) (size_t);
```

## Functions

```C
int _query_new_mode (void);

int _set_new_mode (
  int mode
);

_PNH _query_new_handler (void);

_PNH _set_new_handler (
  _PNH handler
);
```

Microsoft Documentation:

- [\_query_new_mode](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/query-new-mode)
- [\_set_new_mode](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/set-new-mode)
- [\_query_new_handler](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/query-new-handler)
- [\_set_new_handler](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/set-new-handler)
