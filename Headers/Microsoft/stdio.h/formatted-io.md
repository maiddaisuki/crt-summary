# stdio.h | Formatted I/O

## printf-family

```C
// printf variations

int _scprintf (const char *format, ...);

// Microsoft-specific versions
int _snprintf (char *buffer, size_t size, const char *format, ...);
int _snprintf_s (char *buffer, size_t count, size_t size, const char *format, ...);

// versions with _p suffix
int _printf_p (const char *format, ...);
int _fprintf_p (FILE *stream, const char *format, ...);
int _sprintf_p (char *buffer, size_t size, const char *format, ...);
int _scprintf_p (const char *format, ...);

// vprintf variations

int _vscprintf (const char *format, va_list args);

// Microsoft-specific versions
int _vsnprintf (char *buffer, size_t size, const char *format, va_list args);
int _vsnprintf_s (char *buffer, size_t size, size_t count, const char *format, va_list args);

// versions with _p suffix
int _vprintf_p (const char *format, va_list args);
int _vfprintf_p (FILE *stream, const char *format, va_list args);
int _vsprintf_p (char *buffer, size_t size, const char *format, va_list args);
int _vscprintf_p (const char *format, va_list args);
```

Microsoft Documentation:

- [\_scprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scprintf-scprintf-l-scwprintf-scwprintf-l)
- [\_snprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snprintf-snprintf-snprintf-l-snwprintf-snwprintf-l)
- [\_snprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snprintf-s-snprintf-s-l-snwprintf-s-snwprintf-s-l)
- [\_printf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/printf-p-printf-p-l-wprintf-p-wprintf-p-l)
- [\_fprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fprintf-p-fprintf-p-l-fwprintf-p-fwprintf-p-l)
- [\_sprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sprintf-p-sprintf-p-l-swprintf-p-swprintf-p-l)
- [\_scprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scprintf-p-scprintf-p-l-scwprintf-p-scwprintf-p-l)
- [\_vscprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vscprintf-vscprintf-l-vscwprintf-vscwprintf-l)
- [\_vsnprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsnprintf-vsnprintf-vsnprintf-l-vsnwprintf-vsnwprintf-l)
- [\_vsnprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsnprintf-s-vsnprintf-s-vsnprintf-s-l-vsnwprintf-s-vsnwprintf-s-l)
- [\_vprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vprintf-p-vprintf-p-l-vwprintf-p-vwprintf-p-l)
- [\_vfprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vfprintf-p-vfprintf-p-l-vfwprintf-p-vfwprintf-p-l)
- [\_vsprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsprintf-p-vsprintf-p-l-vswprintf-p-vswprintf-p-l)
- [\_vscprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vscprintf-p-vscprintf-p-l-vscwprintf-p-vscwprintf-p-l)

## scanf-family

```C
// scanf variations

int _snscanf (const char *input, size_t length, const char *format, ...)
int _snscanf_s (const char *input, size_t length, const char *format, ...)
```

Microsoft Documentation:

- [\_snscanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snscanf-snscanf-l-snwscanf-snwscanf-l)
- [\_snscanf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snscanf-s-snscanf-s-l-snwscanf-s-snwscanf-s-l)
