# mbstring.h | Character Types

## Functions

```C
int _mbbtype (
  unsigned char mbc,
  int           type
);

int _mbsbtype (
  const unsigned char *mbs,
  int                  offset
);

int _ismbslead (
  const unsigned char *mbs,
  const unsigned char *current
);

int _ismbstrail (
  const unsigned char *mbs,
  const unsigned char *current
);

int _ismbclegal (
  unsigned int c
);

int _ismbcsymbol (
  unsigned int c
);

// Following functions are equivalents of ctype.h functions

int _ismbclower (unsigned int c);
int _ismbcupper (unsigned int c);
int _ismbcalpha (unsigned int c);
int _ismbcdigit (unsigned int c);
int _ismbcalnum (unsigned int c);
int _ismbcpunct (unsigned int c);
int _ismbcspace (unsigned int c);
int _ismbcgraph (unsigned int c);
int _ismbcprint (unsigned int c);
int _ismbcblank (unsigned int c);

unsigned int _mbctolower (unsigned int c);
unsigned int _mbctoupper (unsigned int c);

// Functions specific to code page 932

int _ismbchira (unsigned int c);
int _ismbckata (unsigned int c);

int _ismbcl0 (unsigned int c);
int _ismbcl1 (unsigned int c);
int _ismbcl2 (unsigned int c);
```

Microsoft Documentation:

- [\_mbbtype](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbbtype-mbbtype-l)
- [\_mbsbtype](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbsbtype-mbsbtype-l)
- [\_ismbslead, \_ismbstrail](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbslead-ismbstrail-ismbslead-l-ismbstrail-l)
- [\_ismbclower, \_ismbcupper](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbclower-ismbclower-l-ismbcupper-ismbcupper-l)
- [\_ismbcalpha, \_ismbcdigit, \_ismbcalnum](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbcalnum-functions)
- [\_ismbcpunct, \_ismbcspace, \_ismbcgraph, \_ismbcprint, \_ismbcblank](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbcgraph-functions)
- [\_ismbchira, \_ismbckata](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbchira-ismbchira-l-ismbckata-ismbckata-l)
- [\_ismbcl0, \_ismbcl1, \_ismbcl2](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbcl0-ismbcl0-l-ismbcl1-ismbcl1-l-ismbcl2-ismbcl2-l)
- [\_ismbclegal, \_ismbcsymbol](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbclegal-ismbclegal-l-ismbcsymbol-ismbcsymbol-l)
- [\_mbctolower, \_mbctoupper](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbctolower-mbctolower-l-mbctoupper-mbctoupper-l)
