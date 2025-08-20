# mbstring.h | Multibyte Characters

## Functions

```C
size_t _mbclen_l (const unsigned char* c, _locale_t locale);
unsigned int _mbbtombc_l (unsigned int c, _locale_t locale);
unsigned int _mbctombb_l (unsigned int c, _locale_t locale);
unsigned int _mbctohira_l (unsigned int c, _locale_t locale);
unsigned int _mbctokata_l (unsigned int c, _locale_t locale);
unsigned int _mbcjistojms_l (unsigned int c, _locale_t locale);
unsigned int _mbcjmstojis_l (unsigned int c, _locale_t locale);
```

Microsoft Documentation:

- [\_mbclen_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbclen-mblen-mblen-l?)
- [\_mbbtombc_l, \_mbctombb_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbbtombc-mbbtombc-l)
- [\_mbctohira_l, \_mbctokata_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbctohira-mbctohira-l-mbctokata-mbctokata-l)
- [\_mbcjistojms_l, \_mbcjmstojis_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbcjistojms-mbcjistojms-l-mbcjmstojis-mbcjmstojis-l)
