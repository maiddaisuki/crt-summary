# conio.h | Formatted I/O

## printf family

```C
int _cprintf_l (const char *format, _locale_t locale, ...);
int _cwprintf_l (const wchar_t *format, _locale_t locale, ...);

int _cprintf_s_l (const char *format, _locale_t locale, ...);
int _cwprintf_s_l (const wchar_t *format, _locale_t locale, ...);

int _cprintf_p_l (const char *format, _locale_t locale, ...);
int _cwprintf_p_l (const wchar_t *format, _locale_t locale, ...);

int _vcprintf_l (const char *format, _locale_t locale, va_list args);
int _vcwprintf_l (const wchar_t *format, _locale_t locale, va_list args);

int _vcprintf_s_l (const char *format, _locale_t locale, va_list args);
int _vcwprintf_s_l (const wchar_t *format, _locale_t locale, va_list args);

int _vcprintf_p_l (const char *format, _locale_t locale, va_list args);
int _vcwprintf_p_l (const wchar_t *format, _locale_t locale, va_list args);
```

Microsoft Documentation:

- [\_cprintf_l, \_cwprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cprintf-cprintf-l-cwprintf-cwprintf-l)
- [\_cprintf_s_l, \_cwprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cprintf-s-cprintf-s-l-cwprintf-s-cwprintf-s-l)
- [\_cprintf_p_l, \_cwprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cprintf-p-cprintf-p-l-cwprintf-p-cwprintf-p-l)
- [\_vcprintf_l, \_vcwprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vcprintf-vcprintf-l-vcwprintf-vcwprintf-l)
- [\_vcprintf_s_l, \_vcwprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vcprintf-s-vcprintf-s-l-vcwprintf-s-vcwprintf-s-l)
- [\_vcprintf_p_l, \_vcwprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vcprintf-p-vcprintf-p-l-vcwprintf-p-vcwprintf-p-l)

## scanf family

```C
int _cscanf_l (const char *format, _locale_t locale, ...);
int _cwscanf_l (const wchar_t *format, _locale_t locale, ...);

int _cscanf_s_l (const char *format, _locale_t locale, ...);
int _cwscanf_s_l (const wchar_t *format, _locale_t locale, ...);
```

Microsoft Documentation:

- [\_cscanf_l, \_cwscanf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cscanf-cscanf-l-cwscanf-cwscanf-l)
- [\_cscanf_s_l, \_cwscanf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cscanf-s-cscanf-s-l-cwscanf-s-cwscanf-s-l)
