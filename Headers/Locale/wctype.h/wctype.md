# wctype.h

## Functions

```C
int _iswctype_l (wint_t wc, wctype_t wctype, _locale_t locale);

int _iswlower_l (wint_t wc, _locale_t locale);
int _iswupper_l (wint_t wc, _locale_t locale);
int _iswalpha_l (wint_t wc, _locale_t locale);
int _iswdigit_l (wint_t wc, _locale_t locale);
int _iswalnum_l (wint_t wc, _locale_t locale);
int _iswxdigit_l (wint_t wc, _locale_t locale);
int _iswpunct_l (wint_t wc, _locale_t locale);
int _iswspace_l (wint_t wc, _locale_t locale);
int _iswgraph_l (wint_t wc, _locale_t locale);
int _iswprint_l (wint_t wc, _locale_t locale);
int _iswcntrl_l (wint_t wc, _locale_t locale);
int _iswblank_l (wint_t wc, _locale_t locale);

int _towlower_l (wint_t wc, _locale_t locale);
int _towupper_l (wint_t wc, _locale_t locale);
```

Microsoft Documentation:

- [\_iswctype_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isctype-iswctype-isctype-l-iswctype-l)
- [\_iswalnum_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isalnum-iswalnum-isalnum-l-iswalnum-l)
- [\_iswalpha_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isalpha-iswalpha-isalpha-l-iswalpha-l)
- [\_iswblank_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isblank-iswblank-isblank-l-iswblank-l)
- [\_iswcntrl_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/iscntrl-iswcntrl-iscntrl-l-iswcntrl-l)
- [\_iswdigit_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isdigit-iswdigit-isdigit-l-iswdigit-l)
- [\_iswgraph_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isgraph-iswgraph-isgraph-l-iswgraph-l)
- [\_iswlower_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/islower-iswlower-islower-l-iswlower-l)
- [\_iswpunct_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ispunct-iswpunct-ispunct-l-iswpunct-l)
- [\_iswprint_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isprint-iswprint-isprint-l-iswprint-l)
- [\_iswspace_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isspace-iswspace-isspace-l-iswspace-l)
- [\_iswupper_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isupper-isupper-l-iswupper-iswupper-l)
- [\_iswxdigit_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isxdigit-iswxdigit-isxdigit-l-iswxdigit-l)
- [\_towlower_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tolower-tolower-towlower-tolower-l-towlower-l)
- [\_towupper_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/toupper-toupper-towupper-toupper-l-towupper-l)
