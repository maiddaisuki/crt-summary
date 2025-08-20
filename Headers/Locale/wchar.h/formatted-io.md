# wchar.h | Formatted I/O

## printf-family

```C
// printf variations

int _wprintf_l (const wchar_t *format, _locale_t locale, ...);
int _fwprintf_l (FILE *stream, const wchar_t *format, _locale_t locale, ...);
int _swprintf_l (wchar_t *buffer, size_t size, const wchar_t *format, ...);
// Microsoft-specific version
int __swprintf_l (wchar_t *buffer, const wchar_t *format, _locale_t locale, ...);
int _snwprintf_l (wchar_t *buffer, size_t size, const wchar_t *format, _locale_t locale, ...);

int _wprintf_s_l (const wchar_t *format, _locale_t locale, ...);
int _fwprintf_s_l (FILE *stream, const wchar_t *format, _locale_t locale, ...);
int _swprintf_s_l (wchar_t *buffer, size_t size, const wchar_t *format, _locale_t locale, ...);
int _snwprintf_s_l (wchar_t *buffer, size_t count, size_t size, const wchar_t *format, _locale_t locale, ...);
// "sc" version
int _scwprintf_l (const wchar_t *format, _locale_t locale, va_list args);

int _wprintf_p_l (const wchar_t *format, _locale_t locale, ...);
int _fwprintf_p_l (FILE *stream, const wchar_t *format, _locale_t locale, ...);
int _swprintf_p_l (wchar_t *buffer, size_t size, const wchar_t *format, _locale_t locale, ...);
// "sc" version
int _scwprintf_p_l (const wchar_t *format, _locale_t locale, va_list args);

// vprintf variations

int _vwprintf_l (const wchar_t *format, _locale_t locale, va_list args);
int _vfwprintf_l (FILE *stream, const wchar_t *format, _locale_t locale, va_list args);
int _vswprintf_l (wchar_t *buffer, size_t size, const wchar_t *format, _locale_t locale, va_list args);
// Microsoft-specific version
int __vswprintf_l (wchar_t *buffer, const wchar_t *format, _locale_t locale, va_list args);
int _vsnwprintf_l (wchar_t *buffer, size_t size, const wchar_t *format, _locale_t locale, va_list args);

int _vwprintf_s_l (const wchar_t *format, _locale_t locale, va_list args);
int _vfwprintf_s_l (FILE *stream, const wchar_t *format, _locale_t locale, va_list args);
int _vswprintf_s_l (wchar_t *buffer, size_t size, const wchar_t *format, _locale_t locale, va_list args);
int _vsnwprintf_s_l (wchar_t *buffer, size_t size, size_t count, const wchar_t *format, _locale_t locale, va_list args);
// "sc" version
int _vscwprintf_l (const wchar_t *format, _locale_t locale, va_list args);

int _vwprintf_p_l (const wchar_t *format, _locale_t locale, va_list args);
int _vfwprintf_p_l (FILE *stream, const wchar_t *format, _locale_t locale, va_list args);
int _vswprintf_p_l (wchar_t *buffer, size_t size, const wchar_t *format, _locale_t locale, va_list args);
// "sc" version
int _vscwprintf_p_l (const wchar_t *format, _locale_t locale, va_list args);
```

Microsoft Documentation:

- standard versions:

  - [\_wprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/printf-printf-l-wprintf-wprintf-l)
  - [\_fwprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fprintf-fprintf-l-fwprintf-fwprintf-l)
  - [\_swprintf_l, \_\_swprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sprintf-sprintf-l-swprintf-swprintf-l-swprintf-l)
  - [\_snwprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snprintf-snprintf-snprintf-l-snwprintf-snwprintf-l)

- standard version with \_s suffix:

  - [\_wprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/printf-s-printf-s-l-wprintf-s-wprintf-s-l)
  - [\_fwprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fprintf-s-fprintf-s-l-fwprintf-s-fwprintf-s-l)
  - [\_swprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sprintf-s-sprintf-s-l-swprintf-s-swprintf-s-l)
  - [\_snwprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snprintf-s-snprintf-s-l-snwprintf-s-snwprintf-s-l)

- standard variadic versions:

  - [\_vwprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vprintf-vprintf-l-vwprintf-vwprintf-l)
  - [\_vfwprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vfprintf-vfprintf-l-vfwprintf-vfwprintf-l)
  - [\_vswprintf_l, \_\_vswprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsprintf-vsprintf-l-vswprintf-vswprintf-l-vswprintf-l)
  - [\_vsnwprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsnprintf-vsnprintf-vsnprintf-l-vsnwprintf-vsnwprintf-l)

- variadic versions with \_s suffix:

  - [\_vwprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vprintf-s-vprintf-s-l-vwprintf-s-vwprintf-s-l)
  - [\_vfwprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vfprintf-s-vfprintf-s-l-vfwprintf-s-vfwprintf-s-l)
  - [\_vswprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsprintf-s-vsprintf-s-l-vswprintf-s-vswprintf-s-l)
  - [\_vsnwprintf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsnprintf-s-vsnprintf-s-vsnprintf-s-l-vsnwprintf-s-vsnwprintf-s-l)

- "sc" versions:

  - [\_scwprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scprintf-scprintf-l-scwprintf-scwprintf-l)
  - [\_vscwprintf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vscprintf-vscprintf-l-vscwprintf-vscwprintf-l)

- standard versions with \_p suffix:

  - [\_wprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/printf-p-printf-p-l-wprintf-p-wprintf-p-l)
  - [\_fwprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fprintf-p-fprintf-p-l-fwprintf-p-fwprintf-p-l)
  - [\_swprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sprintf-p-sprintf-p-l-swprintf-p-swprintf-p-l)

- variadic versions with \_p suffix:

  - [\_vwprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vprintf-p-vprintf-p-l-vwprintf-p-vwprintf-p-l)
  - [\_vfwprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vfprintf-p-vfprintf-p-l-vfwprintf-p-vfwprintf-p-l)
  - [\_vswprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vsprintf-p-vsprintf-p-l-vswprintf-p-vswprintf-p-l)

- "sc" versions with \_p suffix:

  - [\_scwprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scprintf-p-scprintf-p-l-scwprintf-p-scwprintf-p-l)
  - [\_vscwprintf_p_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/vscprintf-p-vscprintf-p-l-vscwprintf-p-vscwprintf-p-l)

## scanf-family

```C
// scanf variations

int _wscanf_l (_locale_t locale, const wchar_t *format, ...)
int _fwscanf_l (FILE *stream, _locale_t locale, const wchar_t *format, ...)
int _swscanf_l (const wchar_t *buffer, const wchar_t *format, _locale_t locale, ...)
int _snwscanf_l (const wchar_t *input, size_t length, const wchar_t *format, _locale_t locale, ...)

int _wscanf_s_l (const wchar_t *format, _locale_t locale, ...)
int _fwscanf_s_l (FILE *stream, const wchar_t *format, _locale_t locale, ...)
int _swscanf_s_l (const wchar_t *buffer, const wchar_t *format, _locale_t locale, ...)
int _snwscanf_s_l (const wchar_t *input, size_t length, const wchar_t *format, _locale_t locale, ...)
```

Microsoft Documentation:

- standard versions:

  - [\_wscanf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scanf-scanf-l-wscanf-wscanf-l)
  - [\_fwscanf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fscanf-fscanf-l-fwscanf-fwscanf-l)
  - [\_swscanf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scanf-scanf-l-wscanf-wscanf-l)
  - [\_snwscanf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snscanf-snscanf-l-snwscanf-snwscanf-l)

- standard versions with \_s suffix:

  - [\_wscanf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scanf-s-scanf-s-l-wscanf-s-wscanf-s-l)
  - [\_fwscanf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fscanf-s-fscanf-s-l-fwscanf-s-fwscanf-s-l)
  - [\_swscanf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scanf-s-scanf-s-l-wscanf-s-wscanf-s-l)
  - [\_snwscanf_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/snscanf-s-snscanf-s-l-snwscanf-s-snwscanf-s-l)

Note that Microsoft does not provide locale-specific versions for variadic
`scanf` functions.
