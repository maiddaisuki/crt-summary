# ctype.h

## Functions

```C
int _isleadbyte_l (int c, _locale_t locale);

int _isctype_l (int c, _ctype_t ctype, _locale_t locale);
int _isalpha_l (int c, _locale_t locale);
int _isalnum_l (int c, _locale_t locale);
int _isdigit_l (int c, _locale_t locale);
int _isxdigit_l (int c, _locale_t locale);
int _ispunct_l (int c, _locale_t locale);
int _isspace_l (int c, _locale_t locale);
int _isgraph_l (int c, _locale_t locale);
int _isprint_l (int c, _locale_t locale);
int _iscntrl_l (int c, _locale_t locale);
int _isblank_l (int c, _locale_t locale);

int _iscsym_l (int c, _locale_t locale);
int _iswcsym_l (wint_t wc, _locale_t locale);

int _iscsymf_l (int c, _locale_t locale);
int _iswcsymf_l (wint_t wc, _locale_t locale);

int _tolower_l (int c, _locale_t locale);
int _toupper_l (int c, _locale_t locale);
```

Microsoft Documentation:

- [\_isalnum_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isalnum-iswalnum-isalnum-l-iswalnum-l)
- [\_isalpha_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isalpha-iswalpha-isalpha-l-iswalpha-l)
- [\_isblank_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isblank-iswblank-isblank-l-iswblank-l)
- [\_iscntrl_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/iscntrl-iswcntrl-iscntrl-l-iswcntrl-l)
- [\_isdigit_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isdigit-iswdigit-isdigit-l-iswdigit-l)
- [\_isgraph_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isgraph-iswgraph-isgraph-l-iswgraph-l)
- [\_islower_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/islower-iswlower-islower-l-iswlower-l)
- [\_ispunct_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ispunct-iswpunct-ispunct-l-iswpunct-l)
- [\_isprint_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isprint-iswprint-isprint-l-iswprint-l)
- [\_isspace_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isspace-iswspace-isspace-l-iswspace-l)
- [\_isupper_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isupper-isupper-l-iswupper-iswupper-l)
- [\_isxdigit_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isxdigit-iswxdigit-isxdigit-l-iswxdigit-l)
- [\_tolower_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tolower-tolower-towlower-tolower-l-towlower-l)
- [\_toupper_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/toupper-toupper-towupper-toupper-l-towupper-l)
- [\_isctype_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isctype-iswctype-isctype-l-iswctype-l)
- [\_is[w]csym_l, \_is[w]csymf_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/iscsym-functions)
- [\_isleadbyte_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isleadbyte-isleadbyte-l)
