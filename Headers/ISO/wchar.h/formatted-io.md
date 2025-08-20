# wchar.h | Formatted I/O

## printf-family

```C
// printf variations

int wprintf (const wchar_t *format, ...)
int fwprintf (FILE *stream, const wchar_t *format, ...)
int swprintf (wchar_t *buffer, size_t size, const wchar_t *format, ...)

// Annex-K
int wprintf_s (const wchar_t *format, ...)
int fwprintf_s (FILE *stream, const wchar_t *format, ...)
int swprintf_s (wchar_t *buffer, rsize_t size, const wchar_t *format, ...)

// vprintf variations

int vwprintf (const wchar_t *format, va_list args)
int vfwprintf (FILE *stream, const wchar_t *format, va_list args)
int vswprintf (wchar_t *buffer, size_t size, const wchar_t *format, va_list args)

// Annex-K
int vwprintf_s (const wchar_t *format, va_list args)
int vfwprintf_s (FILE *stream, const wchar_t *format, va_list args)
int vswprintf_s (wchar_t *buffer, rsize_t size, const wchar_t *format, va_list args)
```

Microsoft Documentation:

- [wprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/printf-printf-l-wprintf-wprintf-l)
- [fwprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fprintf-fprintf-l-fwprintf-fwprintf-l)
- [swprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sprintf-sprintf-l-swprintf-swprintf-l-swprintf-l)
- [wprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/printf-s-printf-s-l-wprintf-s-wprintf-s-l)
- [fwprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fprintf-s-fprintf-s-l-fwprintf-s-fwprintf-s-l)
- [swprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sprintf-s-sprintf-s-l-swprintf-s-swprintf-s-l)
- [vwprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vprintf-vprintf-l-vwprintf-vwprintf-l)
- [vfwprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vfprintf-vfprintf-l-vfwprintf-vfwprintf-l)
- [vswprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsprintf-vsprintf-l-vswprintf-vswprintf-l-vswprintf-l)
- [vwprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vprintf-s-vprintf-s-l-vwprintf-s-vwprintf-s-l)
- [vfwprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vfprintf-s-vfprintf-s-l-vfwprintf-s-vfwprintf-s-l)
- [vswprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsprintf-s-vsprintf-s-l-vswprintf-s-vswprintf-s-l)

## scanf-family

```C
// scanf variations

int wscanf (const wchar_t *format, ...)
int fwscanf (FILE *stream, const wchar_t *format, ...)
int swscanf (const wchar_t *buffer, const wchar_t *format, ...)

// Annex-K
int wscanf_s (const wchar_t *format, ...)
int fwscanf_s (FILE *stream, const wchar_t *format, ...)
int swscanf_s (const wchar_t *buffer, const wchar_t *format, ...)

// vscanf variations

int vwscanf (const wchar_t *format, va_list args)
int vfwscanf (FILE *stream, const wchar_t *format, va_list args)
int vswscanf (const wchar_t *buffer, const wchar_t *format, va_list args)

// Annex-K
int vwscanf_s (const wchar_t *format, va_list args)
int vfwscanf_s (FILE *stream, const wchar_t *format, va_list args)
int vswscanf_s (const wchar_t *buffer, const wchar_t *format, va_list args)
```

Microsoft Documentation:

- [wscanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scanf-scanf-l-wscanf-wscanf-l)
- [fwscanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fscanf-fscanf-l-fwscanf-fwscanf-l)
- [swscanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scanf-scanf-l-wscanf-wscanf-l)
- [wscanf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scanf-s-scanf-s-l-wscanf-s-wscanf-s-l)
- [fwscanf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fscanf-s-fscanf-s-l-fwscanf-s-fwscanf-s-l)
- [swscanf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scanf-s-scanf-s-l-wscanf-s-wscanf-s-l)
- [vwscanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vscanf-vwscanf)
- [vfwscanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vfscanf-vfwscanf)
- [vswscanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsscanf-vswscanf)
- [vwscanf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vscanf-s-vwscanf-s)
- [vfwscanf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vfscanf-s-vfwscanf-s)
- [vswscanf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsscanf-s-vswscanf-s)
