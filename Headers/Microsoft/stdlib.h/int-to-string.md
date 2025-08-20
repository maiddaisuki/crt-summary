# stdlib.h | Integer-to-String

## Functions

```C
// itoa
char *_itoa (
  int   value,
  char *buffer,
  int   radix
);

errno_t _itoa_s (
  int    value,
  char  *buffer,
  size_t size,
  int    radix
);

// ltoa
char *_ltoa (
  long  value,
  char *buffer,
  int   radix
);

errno_t _ltoa_s (
  long   value,
  char  *buffer,
  size_t size,
  int    radix
);

// ultoa
char *_ultoa (
  unsigned long value,
  char         *buffer,
  int           radix
);

errno_t _ultoa_s (
  unsigned long value,
  char         *buffer,
  size_t        size,
  int           radix
);

char *_i64toa (
  __int64 value,
  char   *buffer,
  int     radix
);

errno_t _i64toa_s (
  __int64 value,
  char   *buffer,
  size_t  size,
  int     radix
);

char *_ui64toa (
  unsigned __int64 value,
  char            *buffer,
  int              radix
);

errno_t _ui64toa_s (
  unsigned __int64 value,
  char            *buffer,
  size_t           size,
  int              radix
);
```

Microsoft Documentation:

- [\_itoa, \_ltoa, \_ultoa, \_i64toa, \_ui64toa](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/itoa-itow)
- [\_itoa_s, \_ltoa_s, \_ultoa_s, \_i64toa_s, \_ui64toa_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/itoa-s-itow-s)

## Macro Constants

```C
// Buffer size required for `_itoa`
#define _MAX_ITOSTR_BASE16_COUNT
#define _MAX_ITOSTR_BASE10_COUNT
#define _MAX_ITOSTR_BASE8_COUNT
#define _MAX_ITOSTR_BASE2_COUNT

// Buffer size required for `_ltoa`
#define _MAX_LTOSTR_BASE16_COUNT
#define _MAX_LTOSTR_BASE10_COUNT
#define _MAX_LTOSTR_BASE8_COUNT
#define _MAX_LTOSTR_BASE2_COUNT

// Buffer size required for `_ultoa`
#define _MAX_ULTOSTR_BASE16_COUNT
#define _MAX_ULTOSTR_BASE10_COUNT
#define _MAX_ULTOSTR_BASE8_COUNT
#define _MAX_ULTOSTR_BASE2_COUNT

// Buffer size required for `_i64toa`
#define _MAX_I64TOSTR_BASE16_COUNT
#define _MAX_I64TOSTR_BASE10_COUNT
#define _MAX_I64TOSTR_BASE8_COUNT
#define _MAX_I64TOSTR_BASE2_COUNT

// Buffer size required for `_ui64toa`
#define _MAX_UI64TOSTR_BASE16_COUNT
#define _MAX_UI64TOSTR_BASE10_COUNT
#define _MAX_UI64TOSTR_BASE8_COUNT
#define _MAX_UI64TOSTR_BASE2_COUNT
```
