# correct.h | Runtime Errors

## Functions

```C
void _invalid_parameter_noinfo (void);
void _invalid_parameter_noinfo_noreturn (void);

void _invalid_parameter (
  const wchar_t *expression,
  const wchar_t *function,
  const wchar_t *file,
  unsigned int   line,
  uintptr_t      reserved
);

void _invoke_watson (
  const wchar_t *expression,
  const wchar_t *function,
  const wchar_t *file,
  unsigned int   line,
  uintptr_t      reserved
);
```

Microsoft Documentation:

- [\_invalid_parameter_noinfo, \_invalid_parameter_noinfo_noreturn, \_invalid_parameter, \_invoke_watson](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/invalid-parameter-functions)
