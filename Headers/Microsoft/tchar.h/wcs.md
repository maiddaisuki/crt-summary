# tchar.h

These functions exist only for mapping with `_mbs` counterparts. Do not use.

## Functions

```C
size_t _wcsncnt (const wchar_t *count, size_t count);

wchar_t *_wcsncpy_l (wchar_t *dest, const wchar_t *src, size_t count, _locale_t locale);
wchar_t *_wcsncat_l (wchar_t *dest, const wchar_t *src, size_t count, _locale_t locale);

errno_t _wcsncpy_s_l (wchar_t *dest, size_t size, const wchar_t *src, size_t count, _locale_t locale);
errno_t _wcsncat_s_l (wchar_t *dest, size_t size, const wchar_t *src, size_t count, _locale_t locale);

wchar_t *_wcsset_l (wchar_t *str, wchar_t c, _locale_t locale);
wchar_t *_wcsnset_l (wchar_t *str, wchar_t c, size_t size, _locale_t locale);

errno_t _wcsset_s_l (wchar_t *str, size_t size, wchar_t c, _locale_t locale);
errno_t _wcsnset_s_l (wchar_t *str, size_t size, wchar_t c, size_t count, _locale_t locale);

wchar_t *_wcstok_l (wchar_t *str, const wchar_t *delim, _locale_t locale);
wchar_t *_wcstok_s_l (wchar_t *str, const wchar_t *delim, wchar_t **saveptr, _locale_t locale);

unsigned wchar_t *_wcsdec (const unsigned wchar_t *start, const unsigned wchar_t *current);
unsigned wchar_t *_wcsinc (const unsigned wchar_t *current);
wchar_t *_wcsninc (const wchar_t *str, size_t count);
unsigned int _wcsnextc (const wchar_t *str);

wchar_t *_wcsspnp (const wchar_t *str, cosnt wchar_t *charset);
```

Microsoft Documentation:

- [\_wcsncnt](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncnt-wcsncnt-mbsnbcnt-mbsnbcnt-l-mbsnccnt-mbsnccnt-l)
- [\_wcsset_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strset-strset-l-wcsset-wcsset-l-mbsset-mbsset-l)
- [\_wcsnset_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnset-strnset-l-wcsnset-wcsnset-l-mbsnset-mbsnset-l)
- [\_wcsset_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strset-s-strset-s-l-wcsset-s-wcsset-s-l-mbsset-s-mbsset-s-l)
- [\_wcsnset_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnset-s-strnset-s-l-wcsnset-s-wcsnset-s-l-mbsnset-s-mbsnset-s-l)
- [\_wcsncpy_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncpy-strncpy-l-wcsncpy-wcsncpy-l-mbsncpy-mbsncpy-l)
- [\_wcsncpy_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncpy-s-strncpy-s-l-wcsncpy-s-wcsncpy-s-l-mbsncpy-s-mbsncpy-s-l)
- [\_wcsncat_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncat-strncat-l-wcsncat-wcsncat-l-mbsncat-mbsncat-l)
- [\_wcsncat_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncat-s-strncat-s-l-wcsncat-s-wcsncat-s-l-mbsncat-s-mbsncat-s-l)
- [\_wcstok_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtok-strtok-l-wcstok-wcstok-l-mbstok-mbstok-l)
- [\_wcstok_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtok-s-strtok-s-l-wcstok-s-wcstok-s-l-mbstok-s-mbstok-s-l)
- [\_wcsdec](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strdec-wcsdec-mbsdec-mbsdec-l)
- [\_wcsinc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strinc-wcsinc-mbsinc-mbsinc-l)
- [\_wcsninc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strninc-wcsninc-mbsninc-mbsninc-l)
- [\_wcsnextc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnextc-wcsnextc-mbsnextc-mbsnextc-l)
- [\_wcsspnp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strspnp-wcsspnp-mbsspnp-mbsspnp-l)
