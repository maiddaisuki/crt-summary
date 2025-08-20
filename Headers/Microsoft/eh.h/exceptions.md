# eh.h | C++ Exceptions

## Types

```C
typedef void (* terminate_function) (void);
typedef void (* unexpected_function) (void);
```

## Functions

```C
bool __uncaught_exception (void);

void _get_terminate (void);
void _get_unexpected (void);

terminate_function set_terminate (
  terminate_function func
);

unexpected_function set_unexpected (
  unexpected_function func
);
```

Microsoft Documentation:

- [\_\_uncaught_exception](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/uncaught-exception)
- [_get_terminate](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/terminate-crt)
- [_get_unexpected](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/unexpected-crt)
- [set_terminate](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/set-terminate-crt)
- [set_unexpected](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/set-unexpected-crt)
