# wchar.h | I/O

## Character-Based I/O

```C
wint_t _fgetwchar (void);
wint_t _fputwchar (wint_t c);
```

Microsoft Documentation:

- [\_fgetwchar](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fgetchar-fgetwchar)
- [\_fputwchar](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fputchar-fputwchar)

## String-Based I/O

```C
whcar_t *_getws (
  wchar_t *buffer
);

wchar_t *_getws_s (
  wchar_t *buffer,
  size_t   size
);

int _putws (
  const wchar_t *str
);
```

Microsoft Documentation:

- [\_getws](https://learn.microsoft.com/en-us/cpp/c-runtime-library/gets-getws)
- [\_getws_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/gets-s-getws-s)
- [\_putws](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/puts-putws)
