# wctype.h

## Types

```C
typedef /**/ wctrans_t;
typedef /**/ wctype_t;
```

## Functions

```C

wctype_t wctype (
  const char *property
);

int iswctype (
  wint_t   wc,
  wctype_t wctype
);

int iswlower (wint_t wc);
int iswupper (wint_t wc);
int iswalpha (wint_t wc);
int iswdigit (wint_t wc);
int iswalnum (wint_t wc);
int iswxdigit (wint_t wc);
int iswpunct (wint_t wc);
int iswspace (wint_t wc);
int iswgraph (wint_t wc);
int iswprint (wint_t wc);
int iswcntrl (wint_t wc);
/* C99 */
int iswblank (wint_t wc);

wctrans_t wctrans (
  const char *property
);

wint_t towctrans (
  wint_t    wc,
  wctrans_t category
);

int towlower (wint_t wc);
int towupper (wint_t wc);
```

Microsoft Documentation:

- [wctype](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/wctype)
- [iswctype](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isctype-iswctype-isctype-l-iswctype-l)
- [iswalnum](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isalnum-iswalnum-isalnum-l-iswalnum-l)
- [iswalpha](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isalpha-iswalpha-isalpha-l-iswalpha-l)
- [iswblank](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isblank-iswblank-isblank-l-iswblank-l)
- [iswcntrl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/iscntrl-iswcntrl-iscntrl-l-iswcntrl-l)
- [iswdigit](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isdigit-iswdigit-isdigit-l-iswdigit-l)
- [iswgraph](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isgraph-iswgraph-isgraph-l-iswgraph-l)
- [iswlower](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/islower-iswlower-islower-l-iswlower-l)
- [iswpunct](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ispunct-iswpunct-ispunct-l-iswpunct-l)
- [iswprint](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isprint-iswprint-isprint-l-iswprint-l)
- [iswspace](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isspace-iswspace-isspace-l-iswspace-l)
- [iswupper](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isupper-isupper-l-iswupper-iswupper-l)
- [iswxdigit](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isxdigit-iswxdigit-isxdigit-l-iswxdigit-l)
- [wctrans](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/wctrans)
- [towctrans](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/towctrans)
- [towlower](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tolower-tolower-towlower-tolower-l-towlower-l)
- [towupper](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/toupper-toupper-towupper-toupper-l-towupper-l)
