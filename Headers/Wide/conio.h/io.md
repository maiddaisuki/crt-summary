# conio.h | I/O

## Character-Based I/O

```C
wint_t _getwch (void);
wint_t _getwche (void);
wint_t _putwch (wint_t ch);
wint_t _ungetwch (wint_t ch);
```

Microsoft Documentation:

- [\_wgetch](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getch-getwch)
- [\_wgetche](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getch-nolock-getwch-nolock)
- [\_wputch](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getche-getwche)
- [\_wungetch](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getche-nolock-getwche-nolock)

## String-Based I/O

```C
// No longer provided by CRT
wchar_t *_cgetws (
  wchar_t *buffer
);

errno_t *_cgetws_s (
  wchar_t *buffer,
  size_t   size,
  size_t  *read
);

int _cputws (
  const wchar_t *wcs
);
```

Microsoft Documentation:

- [\_cgetws](https://learn.microsoft.com/en-us/cpp/c-runtime-library/cgets-cgetws)
- [\_cgetws_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cgets-s-cgetws-s)
- [\_cputws](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cputs-cputws)
