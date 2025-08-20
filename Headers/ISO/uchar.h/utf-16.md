# uchar.h | UTF-16 Conversion Routines

## Types

```C
typedef /* integer */ char16_t;
```

## Functions

```C
size_t c16rtomb (
  char      *mbchar,
  char16_t   wchar,
  mbstate_t *state
);

size_t mbrtoc16 (
  char16_t   *dest,
  const char *src,
  size_t      max,
  mbstate_t  *state
);
```

Microsoft Documentation:

- [c16rtomb](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/c16rtomb-c32rtomb1)
- [mbrtoc16](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbrtoc16-mbrtoc323)
