# stdlib.h | Invalid Parameter Handler

## Types

```C
typedef void (__cdecl* _invalid_parameter_handler) (
  const wchar_t *,
  const wchar_t *,
  const wchar_t *,
  unsigned int,
  uintptr_t
);
```

## Functions

```C
_invalid_parameter_handler _get_invalid_parameter_handler (void);

_invalid_parameter_handler _set_invalid_parameter_handler (
  _invalid_parameter_handler func
);

_invalid_parameter_handler _get_thread_local_invalid_parameter_handler (void);

_invalid_parameter_handler _set_thread_local_invalid_parameter_handler (
  _invalid_parameter_handler func
);
```

Microsoft Documentation:

- [\_get_invalid_parameter_handler, \_get_thread_local_invalid_parameter_handler](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/get-invalid-parameter-handler-get-thread-local-invalid-parameter-handler)
- [\_set_invalid_parameter_handler, \_set_thread_local_invalid_parameter_handler](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/set-invalid-parameter-handler-set-thread-local-invalid-parameter-handler)

## Macro Constants

```C
#define _TRUNCATE
```

Microsoft Documentation:

- [\_TRUNCATE](https://learn.microsoft.com/en-us/cpp/c-runtime-library/truncate)
