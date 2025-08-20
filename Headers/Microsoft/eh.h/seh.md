# eh.h | Structured Exceptions

## Types

```C
void (*__cdecl _se_set_translator_function) (
  unsigned int,
  struct _EXCEPTION_POINTERS*
);
```

## Functions

```C
_se_set_translator_function _set_se_translator (
  _se_set_translator_function func
);
```

Microsoft Documentation:

- [\_set_se_translator](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/set-se-translator)
