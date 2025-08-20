# conio.h | Formatted I/O

## printf family

```C
int _cwprintf (const wchar_t *format, ...);
int _cwprintf_s (const wchar_t *format, ...);
int _cwprintf_p (const wchar_t *format, ...);

int _vcwprintf (const wchar_t *format, va_list args);
int _vcwprintf_s (const wchar_t *format, va_list args);
int _vcwprintf_p (const wchar_t *format, va_list args);
```

Microsoft Documentation:

- [\_cwprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cprintf-cprintf-l-cwprintf-cwprintf-l)
- [\_cwprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cprintf-s-cprintf-s-l-cwprintf-s-cwprintf-s-l)
- [\_cwprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cprintf-p-cprintf-p-l-cwprintf-p-cwprintf-p-l)
- [\_vcwprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vcprintf-vcprintf-l-vcwprintf-vcwprintf-l)
- [\_vcwprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vcprintf-s-vcprintf-s-l-vcwprintf-s-vcwprintf-s-l)
- [\_vcwprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vcprintf-p-vcprintf-p-l-vcwprintf-p-vcwprintf-p-l)

## scanf family

```C
int _cwscanf (const wchar_t *format, ...);
int _cwscanf_s (const wchar_t *format, ...);
```

Microsoft Documentation:

- [\_cwscanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cscanf-cscanf-l-cwscanf-cwscanf-l)
- [\_cwscanf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cscanf-s-cscanf-s-l-cwscanf-s-cwscanf-s-l)
