# mbctype.h | Multibyte Characters

## Functions

```C
void _mbccpy (
  unsigned char       *dest,
  const unsigned char *src
);

errno_t _mbccpy_s (
  unsigned char       *dest,
  size_t               size,
  int                 *copied,
  const unsigned char *src
);
```

Microsoft Documentation:

- [\_mbccpy](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbccpy-mbccpy-l)
- [\_mbccpy_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbccpy-s-mbccpy-s-l)
