# uchar.h | UTF-32 Conversion Routines

## Types

```C
typedef /* integer */ char32_t;
```

## Functions

```C
size_t c32rtomb (
  char      *mbchar,
  char32_t   wchar,
  mbstate_t *state
);

size_t mbrtoc32 (
  char32_t   *dest,
  const char *src,
  size_t      max,
  mbstate_t  *state
);
```

Microsoft Documentation:

- [c32rtomb](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/c16rtomb-c32rtomb1)
- [mbrtoc32](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbrtoc16-mbrtoc323)
