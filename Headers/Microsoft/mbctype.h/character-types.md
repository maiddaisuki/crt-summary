# mbctype.h | Character Types

## Functions

```C
int _ismbblead (unsigned int c);
int _ismbbtrail (unsigned int c);

int _ismbbalpha (unsigned int c);
int _ismbbalnum (unsigned int c);
int _ismbbpunct (unsigned int c);
int _ismbbgraph (unsigned int c);
int _ismbbprint (unsigned int c);
int _ismbbblank (unsigned int c);

int _ismbbkana (unsigned int c);
int _ismbbkalnum (unsigned int c);
int _ismbbkpunct (unsigned int c);
int _ismbbkprint (unsigned int c);
```

Microsoft Documentation:

- [\_ismbblead](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbblead-ismbblead-l)
- [\_ismbbtrail](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbbtrail-ismbbtrail-l)
- [\_ismbbalpha](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbbalnum-ismbbalnum-l)
- [\_ismbbalnum](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbbalpha-ismbbalpha-l)
- [\_ismbbpunct](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbbpunct-ismbbpunct-l)
- [\_ismbbgraph](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbbgraph-ismbbgraph-l)
- [\_ismbbprint](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbbprint-ismbbprint-l)
- [\_ismbbblank](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbbblank-ismbbblank-l)
- [\_ismbbkana](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbbkana-ismbbkana-l)
- [\_ismbbkalnum](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbbkalnum-ismbbkalnum-l)
- [\_ismbbkpunct](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbbkprint-ismbbkprint-l)
- [\_ismbbkprint](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ismbbkpunct-ismbbkpunct-l)

## Macro Constants

```C
#define _MBC_SINGLE
#define _MBC_LEAD
#define _MBC_TRAIL
#define _MBC_ILLEGAL
```
