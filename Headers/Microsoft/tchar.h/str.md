# tchar.h

These functions exist only for mapping with `_mbs` counterparts. Do not use.

## Functions

```C
size_t _strncnt (const char *str, size_t count);

char *_strset_l (char *str, int c, _locale_t locale);
char *_strnset_l (char *str, int c, size_t count, _locale_t locale);

errno_t _strset_s_l (char *str, size_t size, int c, _locale_t locale);
errno_t _strnset_s_l (char *str, size_t size, int c, size_t count, _locale_t locale);

char *_strncpy_l (char *dest, const char *src, size_t count, _locale_t locale);
char *_strncat_l (char *dest, const char *src, size_t count, _locale_t locale);

errno_t _strncpy_s_l (char *dest, size_t size, const char *src, size_t count, _locale_t locale);
errno_t _strncat_s_l (char *dest, size_t size, const char *src, size_t count, _locale_t locale);

char *_strtok_l (char *str, const char *delim, _locale_t locale);
char *_strtok_s_l (char *str, const char *delim, char **saveptr, _locale_t locale);

unsigned char *_strdec (const char *start, const char *current);
unsigned char *_strinc (const char *current);
char *_strninc (const char *str, size_t count);
int _strnextc (const char *str);

char *_strspnp (const char *str, const char *set);
```

Microsoft Documentation:

- [\_strncnt](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncnt-wcsncnt-mbsnbcnt-mbsnbcnt-l-mbsnccnt-mbsnccnt-l)
- [\_strset_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strset-strset-l-wcsset-wcsset-l-mbsset-mbsset-l)
- [\_strnset_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnset-strnset-l-wcsnset-wcsnset-l-mbsnset-mbsnset-l)
- [\_strset_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strset-s-strset-s-l-wcsset-s-wcsset-s-l-mbsset-s-mbsset-s-l)
- [\_strnset_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnset-s-strnset-s-l-wcsnset-s-wcsnset-s-l-mbsnset-s-mbsnset-s-l)
- [\_strncpy_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncpy-strncpy-l-wcsncpy-wcsncpy-l-mbsncpy-mbsncpy-l)
- [\_strncpy_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncpy-s-strncpy-s-l-wcsncpy-s-wcsncpy-s-l-mbsncpy-s-mbsncpy-s-l)
- [\_strncat_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncat-strncat-l-wcsncat-wcsncat-l-mbsncat-mbsncat-l)
- [\_strncat_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncat-s-strncat-s-l-wcsncat-s-wcsncat-s-l-mbsncat-s-mbsncat-s-l)
- [\_strtok_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtok-strtok-l-wcstok-wcstok-l-mbstok-mbstok-l)
- [\_strtok_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtok-s-strtok-s-l-wcstok-s-wcstok-s-l-mbstok-s-mbstok-s-l)
- [\_strdec](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strdec-wcsdec-mbsdec-mbsdec-l)
- [\_strinc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strinc-wcsinc-mbsinc-mbsinc-l)
- [\_strninc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strninc-wcsninc-mbsninc-mbsninc-l)
- [\_strnextc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnextc-wcsnextc-mbsnextc-mbsnextc-l)
- [\_strspnp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strspnp-wcsspnp-mbsspnp-mbsspnp-l)
