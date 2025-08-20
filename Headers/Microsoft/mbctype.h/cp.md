# mbctype.h | Code Pages

## Functions

```C
int _getmbcp (void);

int _setmbcp (
  int code_page
);
```

Microsoft Documentation:

- [\_getmbcp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getmbcp)
- [\_setmbcp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/setmbcp)

## Macro Constants

```C
// `code_page` argument to `_setmbcp`
#define _MB_CP_LOCALE
#define _MB_CP_SBCS
#define _MB_CP_ANSI
#define _MB_CP_OEM
#define _MB_CP_UTF8
```
