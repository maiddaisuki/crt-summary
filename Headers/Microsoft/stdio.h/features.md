# stdio.h | Stream I/O Features

## Functions

```C
int _get_printf_count_output (void);

int _set_printf_count_output (
  int enabled
);

/**
 * No longer available in CRT.
 */
unsigned int _get_output_format (void);

/**
 * No longer available in CRT.
 */
unsigned int _set_output_format(
  unsigned int format
);
```

Microsoft Documentation:

- [\_get_printf_count_output](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/get-printf-count-output)
- [\_set_printf_count_output](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/set-printf-count-output)
- [\_get_output_format](https://learn.microsoft.com/en-us/cpp/c-runtime-library/get-output-format)
- [\_set_output_format](https://learn.microsoft.com/en-us/cpp/c-runtime-library/set-output-format)

## Macro Constants

```C
// bits used with `format` argument to `_set_output_format`
#define _TWO_DIGIT_EXPONENT
```
