# stdio.h | Formatted I/O

## printf-family

```C
// printf variations

int _printf_l (const char *format, _locale_t locale, ...)
int _fprintf_l (FILE *stream, const char *format, _locale_t locale, ...)
int _sprintf_l (char *buffer, const char *format, _locale_t locale, ...)
int _snprintf_l (char *buffer, size_t size, const char *format, _locale_t locale, ...)

int _printf_s_l (const char *format, _locale_t locale, ...)
int _fprintf_s_l (FILE *stream, const char *format, _locale_t locale, ...)
int _sprintf_s_l (char *buffer, size_t size, const char *format, _locale_t locale, ...)
int _snprintf_s_l (char *buffer, size_t count, size_t size, const char *format, _locale_t locale, ...)
// "sc" version
int _scprintf_l (const char *format, _locale_t locale, ...)

int _printf_p_l (const char *format, _locale_t locale, ...)
int _fprintf_p_l (FILE *stream, const char *format, _locale_t locale, ...)
int _sprintf_p_l (char *buffer, size_t size, const char *format, _locale_t locale, ...)
// "sc" version
int _scprintf_p_l (const char *format, _locale_t locale, ...)

// vprintf variations

int _vprintf_l (const char *format, _locale_t locale, va_list args)
int _vfprintf_l (FILE *stream, const char *format, _locale_t locale, va_list args)
int _vsprintf_l (char *buffer, const char *format, va_list args)
int _vsnprintf_l (char *buffer, size_t size, const char *format, _locale_t locale, va_list args)

int _vprintf_s_l (const char *format, _locale_t locale, va_list args)
int _vfprintf_s_l (FILE *stream, const char *format, _locale_t locale, va_list args)
int _vsprintf_s_l (char *buffer, size_t size, const char *format, _locale_t locale, va_list args)
int _vsnprintf_s_l (char *buffer, size_t size, size_t count, const char *format, _locale_t locale, va_list args)
// "sc" version
int _vscprintf_l (const char *format, _locale_t locale, va_list args)

int _vprintf_p_l (const char *format, _locale_t locale, va_list args)
int _vfprintf_p_l (FILE *stream, const char *format, _locale_t locale, va_list args)
int _vsprintf_p_l (char *buffer, size_t size, const char *format, _locale_t locale, va_list args)
// "sc" version
int _vscprintf_p_l (const char *format, _locale_t locale, va_list args)
```

Microsoft Documentation:

- standard versions:

  - [\_printf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/printf-printf-l-wprintf-wprintf-l)
  - [\_fprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fprintf-fprintf-l-fwprintf-fwprintf-l)
  - [\_sprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sprintf-sprintf-l-swprintf-swprintf-l-swprintf-l)
  - [\_snprintf_l, \_snprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snprintf-snprintf-snprintf-l-snwprintf-snwprintf-l)

- standard version with \_s suffix:

  - [\_printf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/printf-s-printf-s-l-wprintf-s-wprintf-s-l)
  - [\_fprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fprintf-s-fprintf-s-l-fwprintf-s-fwprintf-s-l)
  - [\_sprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sprintf-s-sprintf-s-l-swprintf-s-swprintf-s-l)
  - [\_snprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snprintf-s-snprintf-s-l-snwprintf-s-snwprintf-s-l)

- standard variadic versions:

  - [\_vprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vprintf-vprintf-l-vwprintf-vwprintf-l)
  - [\_vfprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vfprintf-vfprintf-l-vfwprintf-vfwprintf-l)
  - [\_vsprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsprintf-vsprintf-l-vswprintf-vswprintf-l-vswprintf-l)
  - [\_vsnprintf_l, \_vsnprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsnprintf-vsnprintf-vsnprintf-l-vsnwprintf-vsnwprintf-l)

- variadic versions with \_s suffix:

  - [\_vprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vprintf-s-vprintf-s-l-vwprintf-s-vwprintf-s-l)
  - [\_vfprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vfprintf-s-vfprintf-s-l-vfwprintf-s-vfwprintf-s-l)
  - [\_vsprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsprintf-s-vsprintf-s-l-vswprintf-s-vswprintf-s-l)
  - [\_vsnprintf_s_l, \_vsnprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsnprintf-s-vsnprintf-s-vsnprintf-s-l-vsnwprintf-s-vsnwprintf-s-l)

- "sc" versions:

  - [\_scprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scprintf-scprintf-l-scwprintf-scwprintf-l)
  - [\_vscprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vscprintf-vscprintf-l-vscwprintf-vscwprintf-l)

- standard versions with \_p suffix:

  - [\_printf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/printf-p-printf-p-l-wprintf-p-wprintf-p-l)
  - [\_fprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fprintf-p-fprintf-p-l-fwprintf-p-fwprintf-p-l)
  - [\_sprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sprintf-p-sprintf-p-l-swprintf-p-swprintf-p-l)

- variadic versions with \_p suffix:

  - [\_vprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vprintf-p-vprintf-p-l-vwprintf-p-vwprintf-p-l)
  - [\_vfprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vfprintf-p-vfprintf-p-l-vfwprintf-p-vfwprintf-p-l)
  - [\_vsprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsprintf-p-vsprintf-p-l-vswprintf-p-vswprintf-p-l)

- "sc" versions with \_p suffix:

  - [\_scprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scprintf-p-scprintf-p-l-scwprintf-p-scwprintf-p-l)
  - [\_vscprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vscprintf-p-vscprintf-p-l-vscwprintf-p-vscwprintf-p-l)

## scanf-family

```C
// scanf variations

int _scanf_l (_locale_t locale, const char *format, ...)
int _fscanf_l (FILE *stream, _locale_t locale, const char *format, ...)
int _sscanf_l (const char *buffer, const char *format, _locale_t locale, ...)
int _snscanf_l (const char *input, size_t length, const char *format, _locale_t locale, ...)

int _scanf_s_l (_locale_t locale, const char *format, ...)
int _fscanf_s_l (FILE *stream, _locale_t locale, const char *format, ...)
int _sscanf_s_l (const char *buffer, const char *format, _locale_t locale, ...)
int _snscanf_s_l (const char *input, size_t length, const char *format, _locale_t locale, ...)
```

Microsoft Documentation:

- standard versions:

  - [\_scanf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scanf-scanf-l-wscanf-wscanf-l)
  - [\_fscanf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fscanf-fscanf-l-fwscanf-fwscanf-l)
  - [\_sscanf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scanf-scanf-l-wscanf-wscanf-l)
  - [\_snscanf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snscanf-snscanf-l-snwscanf-snwscanf-l)

- standard versions with \_s suffix:

  - [\_scanf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scanf-s-scanf-s-l-wscanf-s-wscanf-s-l)
  - [\_fscanf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fscanf-s-fscanf-s-l-fwscanf-s-fwscanf-s-l)
  - [\_sscanf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scanf-s-scanf-s-l-wscanf-s-wscanf-s-l)
  - [\_snscanf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snscanf-s-snscanf-s-l-snwscanf-s-snwscanf-s-l)

Note that Microsoft does not provide locale-specific versions for variadic
`scanf` functions.
