# mbstring.h | Multibyte Strings

## Functions

There is no locale-specific version for `_mbscpy`, `_mbscat` and `_mbsdup`.

```C
size_t _mbslen_l (const unsigned char *str, _locale_t locale);
size_t _mbsnlen_l (const unsigned char *str, size_t count, _locale_t locale);

size_t _mbstrlen_l (const unsigned char *str, _locale_t locale);
size_t _mbstrnlen_l (const unsigned char *str, size_t count, _locale_t locale);

size_t _mbsnbcnt_l (const unsigned char *count, size_t count, _locale_t locale);
size_t _mbsnccnt_l (const unsigned char *count, size_t count, _locale_t locale);

unsigned char *_mbsset_l (unsigned char *str, int c, _locale_t locale);
unsigned char *_mbsnset_l (unsigned char *str, int c, size_t size, _locale_t locale);
unsigned char *_mbsnbset_l (unsigned char *buffer, unsigned int c, size_t count, _locale_t locale);

errno_t _mbsset_s_l (unsigned char *str, size_t size, int c, _locale_t locale);
errno_t _mbsnset_s_l (unsigned char *str, size_t size, int c, size_t count, _locale_t locale);
errno_t _mbsnbset_s_l (unsigned char *buffer, size_t size, unsigned int c, size_t count, _locale_t locale);

unsigned char *_mbsncpy_l (unsigned char *dest, const unsigned char *src, size_t count, _locale_t locale);
unsigned char *_mbsnbcpy_l (unsigned char *dest, const unsigned char *src, size_t count, _locale_t locale);

unsigned char *_mbsncat_l (unsigned char *dest, const unsigned char *src, size_t count, _locale_t locale);
unsigned char *_mbsnbcat_l (unsigned char *dest, const unsigned char *src, size_t count, _locale_t locale);

errno_t _mbscpy_s_l (unsigned char *dest, size_t size, const unsigned char *src, _locale_t locale);
errno_t _mbsncpy_s_l (unsigned char *dest, size_t size, const unsigned char *src, size_t count, _locale_t locale);
errno_t _mbsnbcpy_s_l (unsigned char *dest, size_t size, const unsigned char *src, size_t count, _locale_t locale);

errno_t _mbscat_s_l (unsigned char *dest, size_t size, const unsigned char *src, _locale_t locale);
errno_t _mbsncat_s_l (unsigned char *dest, size_t size, const unsigned char *src, size_t count, _locale_t locale);
errno_t _mbsnbcat_s_l (unsigned char *dest, size_t size, const unsigned char *src, size_t count, _locale_t locale);

int _mbscmp_l (const unsigned char *string1, const unsigned char *string2, _locale_t locale);
int _mbsncmp_l (const unsigned char *string1, const unsigned char *string2, size_t size, _locale_t locale);
int _mbsnbcmp_l (unsigned char *string1, unsigned char *string2, size_t size, _locale_t locale);

int _mbsicmp_l (const unsigned char *string1, const unsigned char *string2, _locale_t locale);
int _mbsnicmp_l (const unsigned char *string1, const unsigned char *string2, size_t size, _locale_t locale);
int _mbsnbicmp_l (unsigned char *string1, unsigned char *string2, size_t size, _locale_t locale);

int _mbscoll_l (const unsigned char *string1, const unsigned char *string2, _locale_t locale);
int _mbsncoll_l (const char *string1, const char *string2, size_t count, _locale_t locale);
int _mbsnbcoll_l (unsigned char *string1, unsigned char *string2, size_t size, _locale_t locale);

int _mbsicoll_l (const unsigned char *string1, const unsigned char *string2, _locale_t locale);
int _mbsnicoll_l (const unsigned char *string1, const unsigned char *string2, size_t count, _locale_t locale);
int _mbsnbicoll_l (unsigned char *string1, unsigned char *string2, size_t size, _locale_t locale);

unsigned char *_mbschr_l (const unsigned char *str, unsigned int c, _locale_t locale);
unsigned char *_mbsrchr_l (const unsigned char *str, unsigned int c, _locale_t locale);
unsigned char *_mbsstr_l (const unsigned char *str, const unsigned char *substr, _locale_t locale);

unsigned char *_mbspbrk_l (const unsigned char *str, const unsigned char *set, _locale_t locale);

size_t _mbsspn_l (const unsigned char *string, const unsigned char *set, _locale_t locale);
size_t _mbscspn_l (const unsigned char *string, const unsigned char *set, _locale_t locale);

unsigned char *_mbstok_l (unsigned char *str, const unsigned char *delim, _locale_t locale);
unsigned char *_mbstok_s_l (unsigned char *str, const char *delim, unsigned char **saveptr, _locale_t locale);

unsigned char *_mbsrev_l (unsigned char *str, _locale_t locale);

unsigned char *_mbslwr_l (unsigned char *str, _locale_t locale);
unsigned char *_mbsupr_l (unsigned char *str, _locale_t locale);

errno_t _mbslwr_s_l (unsigned char *str, size_t count, _locale_t locale);
errno_t _mbsupr_s_l (unsigned char *str, size_t count, _locale_t locale);

unsigned char *_mbsdec_l (const unsigned char *start, const unsigned char *current, _locale_t locale);
unsigned char *_mbsinc_l (const unsigned char *current, _locale_t locale);
unsigned char *_mbsninc_l (const unsigned char *str, size_t count, _locale_t locale);
unsigned int _mbsnextc_l (const unsigned char *str, _locale_t locale);

unsigned char *_mbsspnp_l (const unsigned char *str, const unsigned char *charset, _locale_t locale);
```

Microsoft Documentation:

- [\_mbslen_l, \_mbstrlen_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strlen-wcslen-mbslen-mbslen-l-mbstrlen-mbstrlen-l)
- [\_mbsnlen_l, \_mbstrnlen_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnlen-strnlen-s)
- [\_mbsnbcnt_l, \_mbsnccnt_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncnt-wcsncnt-mbsnbcnt-mbsnbcnt-l-mbsnccnt-mbsnccnt-l)
- [\_mbsset_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strset-strset-l-wcsset-wcsset-l-mbsset-mbsset-l)
- [\_mbsnset_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnset-strnset-l-wcsnset-wcsnset-l-mbsnset-mbsnset-l)
- [\_mbsnbset_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbset-mbsnbset-l)
- [\_mbsset_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strset-s-strset-s-l-wcsset-s-wcsset-s-l-mbsset-s-mbsset-s-l)
- [\_mbsnset_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnset-s-strnset-s-l-wcsnset-s-wcsnset-s-l-mbsnset-s-mbsnset-s-l)
- [\_mbsnbset_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbset-s-mbsnbset-s-l)
- [\_mbscpy_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcpy-wcscpy-mbscpy)
- [\_mbsncpy_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncpy-strncpy-l-wcsncpy-wcsncpy-l-mbsncpy-mbsncpy-l)
- [\_mbsnbcpy_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbcpy-mbsnbcpy-l)
- [\_mbscpy_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcpy-s-wcscpy-s-mbscpy-s)
- [\_mbsncpy_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncpy-s-strncpy-s-l-wcsncpy-s-wcsncpy-s-l-mbsncpy-s-mbsncpy-s-l)
- [\_mbsnbcpy_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbcpy-s-mbsnbcpy-s-l)
- [\_mbscat_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcat-wcscat-mbscat)
- [\_mbsncat_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncat-strncat-l-wcsncat-wcsncat-l-mbsncat-mbsncat-l)
- [\_mbsnbcat_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbcat-mbsnbcat-l)
- [\_mbscat_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcat-s-wcscat-s-mbscat-s)
- [\_mbsncat_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncat-s-strncat-s-l-wcsncat-s-wcsncat-s-l-mbsncat-s-mbsncat-s-l)
- [\_mbsnbcat_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbcat-s-mbsnbcat-s-l)
- [\_mbsdup_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strdup-wcsdup-mbsdup)
- [\_mbscmp_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcmp-wcscmp-mbscmp)
- [\_mbsncmp_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncmp-wcsncmp-mbsncmp-mbsncmp-l)
- [\_mbsnbcmp_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbcmp-mbsnbcmp-l)
- [\_mbsicmp_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/stricmp-wcsicmp-mbsicmp-stricmp-l-wcsicmp-l-mbsicmp-l)
- [\_mbsnicmp_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnicmp-wcsnicmp-mbsnicmp-strnicmp-l-wcsnicmp-l-mbsnicmp-l)
- [\_mbsnbicmp_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbicmp-mbsnbicmp-l)
- [\_mbscoll_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcoll-wcscoll-mbscoll-strcoll-l-wcscoll-l-mbscoll-l)
- [\_mbsncoll_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strncoll-wcsncoll-mbsncoll-strncoll-l-wcsncoll-l-mbsncoll-l)
- [\_mbsnbcoll_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbcoll-mbsnbcoll-l-mbsnbicoll-mbsnbicoll-l)
- [\_mbsicoll_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/stricoll-wcsicoll-mbsicoll-stricoll-l-wcsicoll-l-mbsicoll-l)
- [\_mbsnicoll_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnicoll-wcsnicoll-mbsnicoll-strnicoll-l-wcsnicoll-l-mbsnicoll-l)
- [\_mbsnbicoll_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsnbcoll-mbsnbcoll-l-mbsnbicoll-mbsnbicoll-l)
- [\_mbschr_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strchr-wcschr-mbschr-mbschr-l)
- [\_mbsrchr_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strrchr-wcsrchr-mbsrchr-mbsrchr-l)
- [\_mbsstr_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strstr-wcsstr-mbsstr-mbsstr-l)
- [\_mbspbrk_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strpbrk-wcspbrk-mbspbrk-mbspbrk-l)
- [\_mbsspn_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strspn-wcsspn-mbsspn-mbsspn-l)
- [\_mbscspn_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strcspn-wcscspn-mbscspn-mbscspn-l)
- [\_mbstok_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtok-strtok-l-wcstok-wcstok-l-mbstok-mbstok-l)
- [\_mbstok_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtok-s-strtok-s-l-wcstok-s-wcstok-s-l-mbstok-s-mbstok-s-l)
- [\_mbsrev_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strrev-wcsrev-mbsrev-mbsrev-l)
- [\_mbslwr_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strlwr-wcslwr-mbslwr-strlwr-l-wcslwr-l-mbslwr-l)
- [\_mbsupr_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strlwr-s-strlwr-s-l-mbslwr-s-mbslwr-s-l-wcslwr-s-wcslwr-s-l)
- [\_mbslwr_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strupr-strupr-l-mbsupr-mbsupr-l-wcsupr-l-wcsupr)
- [\_mbsupr_s_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strupr-s-strupr-s-l-mbsupr-s-mbsupr-s-l-wcsupr-s-wcsupr-s-l)
- [\_mbsdec_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strdec-wcsdec-mbsdec-mbsdec-l)
- [\_mbsinc_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strinc-wcsinc-mbsinc-mbsinc-l)
- [\_mbsninc_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strninc-wcsninc-mbsninc-mbsninc-l)
- [\_mbsnextc_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strnextc-wcsnextc-mbsnextc-mbsnextc-l)
- [\_mbsspnp_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strspnp-wcsspnp-mbsspnp-mbsspnp-l)
