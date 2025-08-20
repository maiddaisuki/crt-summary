# wchar.h | Formatted I/O

## printf-family

```C
// printf variations

int _scwprintf (const wchar_t *format, ...);

// Microsoft-specific version
int _swprintf (wchar_t *buffer, const wchar_t *format, ...);

int _snwprintf (wchar_t *buffer, size_t size, const wchar_t *format, ...);
int _snwprintf_s (wchar_t *buffer, size_t size, size_t size, const wchar_t *format, ...);

// Version with _p suffix
int _wprintf_p (const wchar_t *format, ...);
int _fwprintf_p (FILE *stream, const wchar_t *format, ...);
int _swprintf_p (wchar_t *buffer, size_t size, const wchar_t *format, ...);
int _scwprintf_p (const wchar_t *format, ...);

// vprintf variations

int _vscwprintf (const wchar_t *format, va_list args);

int _vsnwprintf (wchar_t *buffer, size_t size, const wchar_t *format, va_list args);
int _vsnwprintf_s (wchar_t *buffer, size_t size, size_t count, const wchar_t *format, va_list args);

// Version with _p suffix
int _vwprintf_p (const wchar_t *format, va_list args);
int _vfwprintf_p (FILE *stream, const wchar_t *format, va_list args);
int _vswprintf_p (wchar_t *buffer, size_t size, const wchar_t *format, va_list args);
int _vscwprintf_p (const wchar_t *format, ...);
```

Microsoft Documentation:

- [\_scwprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scprintf-scprintf-l-scwprintf-scwprintf-l)
- [\_swprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snprintf-snprintf-snprintf-l-snwprintf-snwprintf-l)
- [\_snwprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snprintf-snprintf-snprintf-l-snwprintf-snwprintf-l)
- [\_snwprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snprintf-s-snprintf-s-l-snwprintf-s-snwprintf-s-l)
- [\_wprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/printf-p-printf-p-l-wprintf-p-wprintf-p-l)
- [\_fwprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fprintf-p-fprintf-p-l-fwprintf-p-fwprintf-p-l)
- [\_swprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sprintf-p-sprintf-p-l-swprintf-p-swprintf-p-l)
- [\_scwprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scprintf-p-scprintf-p-l-scwprintf-p-scwprintf-p-l)
- [\_vscwprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vscprintf-vscprintf-l-vscwprintf-vscwprintf-l)
- [\_vsnwprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsnprintf-vsnprintf-vsnprintf-l-vsnwprintf-vsnwprintf-l)
- [\_vsnwprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsnprintf-s-vsnprintf-s-vsnprintf-s-l-vsnwprintf-s-vsnwprintf-s-l)
- [\_vwprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vprintf-p-vprintf-p-l-vwprintf-p-vwprintf-p-l)
- [\_vfwprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vfprintf-p-vfprintf-p-l-vfwprintf-p-vfwprintf-p-l)
- [\_vswprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsprintf-p-vsprintf-p-l-vswprintf-p-vswprintf-p-l)
- [\_vscwprintf_p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vscprintf-p-vscprintf-p-l-vscwprintf-p-vscwprintf-p-l)

## scanf-family

```C
// scanf variations

int _snwscanf (const wchar_t *input, size_t length, const wchar_t *format, ...)
int _snwscanf_s (const wchar_t *input, size_t length, const wchar_t *format, ...)
```

Microsoft Documentation:

- [\_snwscanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snscanf-snscanf-l-snwscanf-snwscanf-l)
- [\_snwscanf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snscanf-s-snscanf-s-l-snwscanf-s-snwscanf-s-l)
