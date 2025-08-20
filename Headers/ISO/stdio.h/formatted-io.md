# stdio.h | Formatted I/O

## printf-family

```C
// printf variations

int printf (const char *format, ...)
int fprintf (FILE *stream, const char *format, ...)
int sprintf (char *buffer, const char *format, ...)
/* C99 */
int snprintf (char *buffer, size_t size, const char *format, ...)

// Annex-K
int printf_s (const char *format, ...)
int fprintf_s (FILE *stream, const char *format, ...)
int sprintf_s (char *buffer, rsize_t size, const char *format, ...)

// vprintf variations

int vprintf (const char *format, va_list args)
int vfprintf (FILE *stream, const char *format, va_list args)
int vsprintf (char *buffer, const char *format, va_list args)
/* C99 */
int vsnprintf (char *buffer, size_t size, const char *format, va_list args)

// Annex-K
int vprintf_s (const char *format, va_list args)
int vfprintf_s (FILE *stream, const char *format, va_list args)
int vsprintf_s (char *buffer, rsize_t size, const char *format, va_list args)
int vsnprintf_s (char *buffer, size_t size, size_t count, const char *format, va_list args)
```

Microsoft Documentation:

- [printf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/printf-printf-l-wprintf-wprintf-l)
- [fprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fprintf-fprintf-l-fwprintf-fwprintf-l)
- [sprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sprintf-sprintf-l-swprintf-swprintf-l-swprintf-l)
- [snprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snprintf-snprintf-snprintf-l-snwprintf-snwprintf-l)
- [printf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/printf-s-printf-s-l-wprintf-s-wprintf-s-l)
- [fprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fprintf-s-fprintf-s-l-fwprintf-s-fwprintf-s-l)
- [sprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sprintf-s-sprintf-s-l-swprintf-s-swprintf-s-l)
- [vprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vprintf-vprintf-l-vwprintf-vwprintf-l)
- [vfprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vfprintf-vfprintf-l-vfwprintf-vfwprintf-l)
- [vsprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsprintf-vsprintf-l-vswprintf-vswprintf-l-vswprintf-l)
- [vsnprintf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsnprintf-vsnprintf-vsnprintf-l-vsnwprintf-vsnwprintf-l)
- [vprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vprintf-s-vprintf-s-l-vwprintf-s-vwprintf-s-l)
- [vfprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vfprintf-s-vfprintf-s-l-vfwprintf-s-vfwprintf-s-l)
- [vsprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsprintf-s-vsprintf-s-l-vswprintf-s-vswprintf-s-l)
- [vsnprintf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsnprintf-s-vsnprintf-s-vsnprintf-s-l-vsnwprintf-s-vsnwprintf-s-l)

## scanf-family

```C
// scanf variations

// C99
int scanf (const char *format, ...)
int fscanf (FILE *stream, const char *format, ...)
int sscanf (const char *buffer, const char *format, ...)

// Annex-K
int scanf_s (const char *format, ...)
int fscanf_s (FILE *stream, const char *format, ...)
int sscanf_s (const char *buffer, const char *format, ...)

// vscanf variations

int vscanf (const char *format, va_list args)
int vfscanf (FILE *stream, const char *format, va_list args)
int vsscanf (const char *buffer, const char *format, va_list args)

// Annex-K
int vscanf_s (const char *format, va_list args)
int vfscanf_s (FILE *stream, const char *format, va_list args)
int vsscanf_s (const char *buffer, const char *format, va_list args)
```

Microsoft Documentation:

- [scanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scanf-scanf-l-wscanf-wscanf-l)
- [fscanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fscanf-fscanf-l-fwscanf-fwscanf-l)
- [sscanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scanf-scanf-l-wscanf-wscanf-l)
- [scanf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scanf-s-scanf-s-l-wscanf-s-wscanf-s-l)
- [fscanf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fscanf-s-fscanf-s-l-fwscanf-s-fwscanf-s-l)
- [sscanf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scanf-s-scanf-s-l-wscanf-s-wscanf-s-l)
- [vscanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vscanf-vwscanf)
- [vfscanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vfscanf-vfwscanf)
- [vsscanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsscanf-vswscanf)
- [vscanf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vscanf-s-vwscanf-s)
- [vfscanf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vfscanf-s-vfwscanf-s)
- [vsscanf_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsscanf-s-vswscanf-s)
