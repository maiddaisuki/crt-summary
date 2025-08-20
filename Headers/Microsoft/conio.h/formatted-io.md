# conio.h | Formatted I/O

## printf family

```C
int _cprintf (const char *format, ...);
int _cprintf_s (const char *format, ...);
int _cprintf_p (const char *format, ...);

int _vcprintf (const char *format, va_list args);
int _vcprintf_s (const char *format, va_list args);
int _vcprintf_p (const char *format, va_list args);
```

Microsoft Documentation:

- [\_cprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cprintf-cprintf-l-cwprintf-cwprintf-l)
- [\_cprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cprintf-s-cprintf-s-l-cwprintf-s-cwprintf-s-l)
- [\_cprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cprintf-p-cprintf-p-l-cwprintf-p-cwprintf-p-l)
- [\_vcprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vcprintf-vcprintf-l-vcwprintf-vcwprintf-l)
- [\_vcprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vcprintf-s-vcprintf-s-l-vcwprintf-s-vcwprintf-s-l)
- [\_vcprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vcprintf-p-vcprintf-p-l-vcwprintf-p-vcwprintf-p-l)

## scanf family

```C
int _cscanf (const char *format, ...);
int _cscanf_s (const char *format, ...);
```

Microsoft Documentation:

- [\_cscanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cscanf-cscanf-l-cwscanf-cwscanf-l)
- [\_cscanf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cscanf-s-cscanf-s-l-cwscanf-s-cwscanf-s-l)
