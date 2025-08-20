# ctype.h

## Functions

```C
int isleadbyte (int c);

int _isctype (int c, _ctype_t ctype);

// iscsym
int __iscsym (int c);
int __iswcsym (wint_t wc);

// iscsymf
int __iscsymf (int c);
int __iswcsymf (wint_t wc);
```

Microsoft Documentation:

- [\_isctype](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isctype-iswctype-isctype-l-iswctype-l)
- [\_is[w]csym, \_is[w]csymf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/iscsym-functions)
- [isleadbyte](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/isleadbyte-isleadbyte-l)

## Macro Constants

```C
// bits for `ctype` argument to `_isctype` function
#define _ALPHA
#define _BLANK
#define _CONTROL
#define _DIGIT
#define _LOWER
#define _PUNCT
#define _BLANK
#define _SPACE
#define _UPPER
#define _HEX
```
