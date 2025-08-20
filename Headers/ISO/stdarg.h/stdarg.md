# stdarg.h

## Types

```C
typedef /**/ va_list;
```

## Macros

```C
void va_start (va_list list, arg);
type va_arg (va_list list, type);
void va_end (va_list list);
/* C99 */
void va_copy (va_list dest, va_list src);
```

Microsoft Documentation:

- [va_start, va_arg, va_end, va_copy](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/va-arg-va-copy-va-end-va-start)
