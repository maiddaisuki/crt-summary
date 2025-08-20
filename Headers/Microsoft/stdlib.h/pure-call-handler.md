# stdlib.h | C++ Pure Call Handler

## Types

```C
typedef void (__cdecl* _purecall_handler) (void);
```

## Functions

```C
_purecall_handler _get_purecall_handler (void);

_purecall_handler _set_purecall_handler (
  _purecall_handler handler
);
```

Microsoft Documentation:

- [\_get_purecall_handler, \_set_purecall_handler](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/get-purecall-handler-set-purecall-handler)
