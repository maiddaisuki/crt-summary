# stdlib.h | Integer-to-String

## Functions

```C
wchar_t *_itow (
  int      value,
  wchar_t *buffer,
  int      radix
);

errno_t _itow_s (
  int      value,
  wchar_t *buffer,
  size_t   size,
  int      radix
);

wchar_t *_ltow (
  long     value,
  wchar_t *buffer,
  int      radix
);

errno_t _ltow_s (
  long     value,
  wchar_t *buffer,
  size_t   size,
  int      radix
);

wchar_t *_ultow (
  unsigned long value,
  wchar_t      *buffer,
  int           radix
);

errno_t _ultow_s (
  unsigned long value,
  wchar_t      *buffer,
  size_t        size,
  int           radix
);

wchar_t *_i64tow (
  __int64  value,
  wchar_t *buffer,
  int      radix
);

errno_t _i64tow_s (
  __int64  value,
  wchar_t *buffer,
  size_t   size,
  int      radix
);

wchar_t *_ui64tow (
  unsigned __int64 value,
  wchar_t         *buffer,
  int              radix
);

errno_t _ui64tow_s (
  unsigned __int64 value,
  wchar_t         *buffer,
  size_t           size,
  int              radix
);
```

Microsoft Documentation:

- [\_itow, \_ltow, \_ultow, \_i64tow, \_ui64tow](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/itoa-itow)
- [\_itow_s, \_ltow_s, \_ultow_s, \_i64tow_s, \_ui64tow_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/itoa-s-itow-s)

## See Also
