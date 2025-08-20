# mbstring.h | Character Types

## Functions

```C
int _mbbtype_l (unsiged char c, int type, _locale_t locale);
int _mbsbtype_l (const unsigned cahr *mbstr, int count, _locale_t locale);
int _ismbslead_l (const unsigned char *str, const unsigned char *current, _locale_t locale);
int _ismbstrail_l (const unsigned char *str, const unsigned char *current, _locale_t locale);
int _ismbclegal_l (unsigned int c,_locale_t locale);
int _ismbcsymbol_l (unsigned int c,_locale_t locale);
int _ismbclower_l (unsigned int c, _locale_t locale);
int _ismbcupper_l (unsigned int c, _locale_t locale);
int _ismbcalpha_l (unsigned int c, _locale_t locale);
int _ismbcdigit_l (unsigned int c, _locale_t locale);
int _ismbcalnum_l (unsigned int c, _locale_t locale);
int _ismbcpunct_l (unsigned int c, _locale_t locale);
int _ismbcspace_l (unsigned int c, _locale_t locale);
int _ismbcgraph_l (unsigned int c, _locale_t locale);
int _ismbcprint_l (unsigned int c, _locale_t locale);
int _ismbcblank_l (unsigned int c, _locale_t locale);
unsigned int _mbctolower_ (unsigned int c, _locale_t locale);
unsigned int _mbctoupper_ (unsigned int c, _locale_t locale);
int _ismbchira_l (unsigned int c, _locale_t locale);
int _ismbckata_l (unsigned int c, _locale_t locale);
int _ismbcl0_l (unsigned int c, _locale_t locale);
int _ismbcl1_l (unsigned int c, _locale_t locale);
int _ismbcl2_l (unsigned int c, _locale_t locale);
```

Microsoft Documentation:

- [\_mbbtype_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbbtype-mbbtype-l)
- [\_mbsbtype_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsbtype-mbsbtype-l)
- [\_ismbslead_l, \_ismbstrail_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbslead-ismbstrail-ismbslead-l-ismbstrail-l)
- [\_ismbclower_l, \_ismbcupper_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbclower-ismbclower-l-ismbcupper-ismbcupper-l)
- [\_ismbcalpha_l, \_ismbcdigit_l, \_ismbcalnum_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbcalnum-functions)
- [\_ismbcpunct_l, \_ismbcspace_l, \_ismbcgraph_l, \_ismbcprint_l, \_ismbcblank_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbcgraph-functions)
- [\_ismbchira_l, \_ismbckata_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbchira-ismbchira-l-ismbckata-ismbckata-l)
- [\_ismbcl0_l, \_ismbcl1_l, \_ismbcl2_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbcl0-ismbcl0-l-ismbcl1-ismbcl1-l-ismbcl2-ismbcl2-l)
- [\_ismbclegal_l, \_ismbcsymbol_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbclegal-ismbclegal-l-ismbcsymbol-ismbcsymbol-l)
- [\_mbctolower_l, \_mbctoupper_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbctolower-mbctolower-l-mbctoupper-mbctoupper-l)
