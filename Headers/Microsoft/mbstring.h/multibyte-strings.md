# mbstring.h | Multibyte Strings

The `_mbscpy`, `_mbscat` and `_mbsdup` are no longer provided by CRT.

## Functions

```C
size_t _mbslen (const unsigned char *str);
size_t _mbsnlen (const unsigned char *str, size_t count);

size_t _mbstrlen (const unsigned char *str);
size_t _mbstrnlen (const unsigned char *str, size_t count);

size_t _mbsnbcnt (const unsigned char *count, size_t count);
size_t _mbsnccnt (const unsigned char *count, size_t count);

unsigned char *_mbsset (unsigned char *str, unsigned int c);
unsigned char *_mbsnset (unsigned char *str, unsigned int c, size_t size);
unsigned char *_mbsnbset (unsigned char *buffer, unsigned int c, size_t count);

errno_t _mbsset_s (unsigned char *str, size_t size, unsigned int c);
errno_t _mbsnset_s (unsigned char *str, size_t size, unsigned int c, size_t count);
errno_t _mbsnbset_s (unsigned char *buffer, size_t size, unsigned int c, size_t count);

unsigned char *_mbscpy (unsigned char *dest, const unsigned char *src);
unsigned char *_mbsncpy (unsigned char *dest, const unsigned char *src, size_t count);
unsigned char *_mbsnbcpy (unsigned char *dest, const unsigned char *src, size_t count);

errno_t _mbscpy_s (unsigned char *dest, rsize_t size, const unsigned char *src);
errno_t _mbsncpy_s (unsigned char *dest, rsize_t size, const unsigned char *src, size_t count);
errno_t _mbsnbcpy_s (unsigned char *dest, size_t size, const unsigned char *src, size_t count);

unsigned char *_mbscat (unsigned char *dest, const unsigned char *src);
unsigned char *_mbsncat (unsigned char *dest, const unsigned char *src, size_t count);
unsigned char *_mbsnbcat (unsigned char *dest, const unsigned char *src, size_t count);

errno_t _mbscat_s (unsigned char *dest, size_t size, const unsigned char *src);
errno_t _mbsncat_s (unsigned char *dest, size_t size, const unsigned char *src, size_t count);
errno_t _mbsnbcat_s (unsigned char *dest, size_t size, const unsigned char *src, size_t count);

unsigned char *_mbsdup (const unsigned char *mbs);

int _mbscmp (const unsigned char *string1, const unsigned char *string2);
int _mbsncmp (const unsigned char *string1, const unsigned char *string2, size_t size);
int _mbsnbcmp (unsigned char *string1, unsigned char *string2, size_t size);

int _mbsicmp (const unsigned char *string1, const unsigned char *string2);
int _mbsnicmp (const unsigned char *string1, const unsigned char *string2, size_t size);
int _mbsnbicmp (unsigned char *string1, unsigned char *string2, size_t size);

int _mbscoll (const unsigned char *string1, const unsigned char *string2);
int _mbsncoll (const char *string1, const char *string2, size_t count);
int _mbsnbcoll (unsigned char *string1, unsigned char *string2, size_t size);

int _mbsicoll (const unsigned char *string1, const unsigned char *string2);
int _mbsnicoll (const unsigned char *string1, const unsigned char *string2, size_t count);
int _mbsnbicoll (unsigned char *string1, unsigned char *string2, size_t size);

unsigned char *_mbschr (const unsigned char *str, unsigned int c);
unsigned char *_mbsrchr (const unsigned char *str, unsigned int c);
unsigned char *_mbsstr (const unsigned char *str, const unsigned char *substr);

unsigned char *_mbspbrk (const unsigned char *str, const unsigned char *set);

size_t _mbsspn (const unsigned char *string, const unsigned char *set);
size_t _mbscspn (const unsigned char *string, const unsigned char *set);

unsigned char *_mbstok (unsigned char *str, const unsigned char *delim);
unsigned char *_mbstok_s (unsigned char *str, const unsigned char *delim, unsigned char **saveptr);

unsigned char *_mbsrev (unsigned char *str);

unsigned char *_mbslwr (unsigned char *str);
unsigned char *_mbsupr (unsigned char *str);

errno_t _mbslwr_s (unsigned char *str, size_t count);
errno_t _mbsupr_s (unsigned char *str, size_t count);

unsigned char *_mbsdec (const unsigned char *start, const unsigned char *current);
unsigned char *_mbsinc (const unsigned char *current);
unsigned char *_mbsninc (const unsigned char *str, size_t count);
unsigned int _mbsnextc (const unsigned char *str);

unsigned char *_mbsspnp (const unsigned char *str, cosnt unsigned char *charset);
```

Microsoft Documentation:

- [\_mbslen, \_mbstrlen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strlen-wcslen-mbslen-mbslen-l-mbstrlen-mbstrlen-l)
- [\_mbsnlen, \_mbstrnlen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnlen-strnlen-s)
- [\_mbsnbcnt, \_mbsnccnt](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncnt-wcsncnt-mbsnbcnt-mbsnbcnt-l-mbsnccnt-mbsnccnt-l)
- [\_mbsset](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strset-strset-l-wcsset-wcsset-l-mbsset-mbsset-l)
- [\_mbsnset](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnset-strnset-l-wcsnset-wcsnset-l-mbsnset-mbsnset-l)
- [\_mbsnbset](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbset-mbsnbset-l)
- [\_mbsset_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strset-s-strset-s-l-wcsset-s-wcsset-s-l-mbsset-s-mbsset-s-l)
- [\_mbsnset_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnset-s-strnset-s-l-wcsnset-s-wcsnset-s-l-mbsnset-s-mbsnset-s-l)
- [\_mbsnbset_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbset-s-mbsnbset-s-l)
- [\_mbscpy](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcpy-wcscpy-mbscpy)
- [\_mbsncpy](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncpy-strncpy-l-wcsncpy-wcsncpy-l-mbsncpy-mbsncpy-l)
- [\_mbsnbcpy](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbcpy-mbsnbcpy-l)
- [\_mbscpy_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcpy-s-wcscpy-s-mbscpy-s)
- [\_mbsncpy_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncpy-s-strncpy-s-l-wcsncpy-s-wcsncpy-s-l-mbsncpy-s-mbsncpy-s-l)
- [\_mbsnbcpy_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbcpy-s-mbsnbcpy-s-l)
- [\_mbscat](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcat-wcscat-mbscat)
- [\_mbsncat](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncat-strncat-l-wcsncat-wcsncat-l-mbsncat-mbsncat-l)
- [\_mbsnbcat](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbcat-mbsnbcat-l)
- [\_mbscat_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcat-s-wcscat-s-mbscat-s)
- [\_mbsncat_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncat-s-strncat-s-l-wcsncat-s-wcsncat-s-l-mbsncat-s-mbsncat-s-l)
- [\_mbsnbcat_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbcat-s-mbsnbcat-s-l)
- [\_mbsdup](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strdup-wcsdup-mbsdup)
- [\_mbscmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcmp-wcscmp-mbscmp)
- [\_mbsncmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncmp-wcsncmp-mbsncmp-mbsncmp-l)
- [\_mbsnbcmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbcmp-mbsnbcmp-l)
- [\_mbsicmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/stricmp-wcsicmp-mbsicmp-stricmp-l-wcsicmp-l-mbsicmp-l)
- [\_mbsnicmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnicmp-wcsnicmp-mbsnicmp-strnicmp-l-wcsnicmp-l-mbsnicmp-l)
- [\_mbsnbicmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbicmp-mbsnbicmp-l)
- [\_mbscoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcoll-wcscoll-mbscoll-strcoll-l-wcscoll-l-mbscoll-l)
- [\_mbsncoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncoll-wcsncoll-mbsncoll-strncoll-l-wcsncoll-l-mbsncoll-l)
- [\_mbsnbcoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbcoll-mbsnbcoll-l-mbsnbicoll-mbsnbicoll-l)
- [\_mbsicoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/stricoll-wcsicoll-mbsicoll-stricoll-l-wcsicoll-l-mbsicoll-l)
- [\_mbsnicoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnicoll-wcsnicoll-mbsnicoll-strnicoll-l-wcsnicoll-l-mbsnicoll-l)
- [\_mbsnbicoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbcoll-mbsnbcoll-l-mbsnbicoll-mbsnbicoll-l)
- [\_mbschr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strchr-wcschr-mbschr-mbschr-l)
- [\_mbsrchr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strrchr-wcsrchr-mbsrchr-mbsrchr-l)
- [\_mbsstr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strstr-wcsstr-mbsstr-mbsstr-l)
- [\_mbspbrk](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strpbrk-wcspbrk-mbspbrk-mbspbrk-l)
- [\_mbsspn](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strspn-wcsspn-mbsspn-mbsspn-l)
- [\_mbscspn](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcspn-wcscspn-mbscspn-mbscspn-l)
- [\_mbstok](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtok-strtok-l-wcstok-wcstok-l-mbstok-mbstok-l)
- [\_mbstok_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtok-s-strtok-s-l-wcstok-s-wcstok-s-l-mbstok-s-mbstok-s-l)
- [\_mbsrev](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strrev-wcsrev-mbsrev-mbsrev-l)
- [\_mbslwr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strlwr-wcslwr-mbslwr-strlwr-l-wcslwr-l-mbslwr-l)
- [\_mbsupr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strlwr-s-strlwr-s-l-mbslwr-s-mbslwr-s-l-wcslwr-s-wcslwr-s-l)
- [\_mbslwr_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strupr-strupr-l-mbsupr-mbsupr-l-wcsupr-l-wcsupr)
- [\_mbsupr_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strupr-s-strupr-s-l-mbsupr-s-mbsupr-s-l-wcsupr-s-wcsupr-s-l)
- [\_mbsdec](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strdec-wcsdec-mbsdec-mbsdec-l)
- [\_mbsinc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strinc-wcsinc-mbsinc-mbsinc-l)
- [\_mbsninc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strninc-wcsninc-mbsninc-mbsninc-l)
- [\_mbsnextc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnextc-wcsnextc-mbsnextc-mbsnextc-l)
- [\_mbsspnp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strspnp-wcsspnp-mbsspnp-mbsspnp-l)
