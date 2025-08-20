# wchar.h | I/O

## Character-Based I/O

```C
wint_t getwchar (void);
wint_t putwchar (wint_t c);

wint_t getwc (FILE *stream);
wint_t putwc (wint_t c, FILE *stream);

wint_t fgetwc (FILE *stream);
wint_t fputwc (wint_t c, FILE *stream);

wint_t ungetwc (wint_t c, FILE *stream);
```

Microsoft Documentation:

- [getwchar](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getchar-getwchar)
- [putwchar](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/putchar-putwchar)
- [getwc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getc-getwc)
- [putwc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/putc-putwc)
- [fgetwc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fgetc-fgetwc)
- [fputwc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fputc-fputwc)
- [ungetwc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ungetc-ungetwc)

## String-Based I/O

```C
wchar_t *fgetws (
  wchar_t *buffer,
  int      size,
  FILE    *stream
);

int fputws (
  wchar_t *wcs,
  FILE    *stream
);
```

Microsoft Documentation:

- [fgetws](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fgets-fgetws)
- [fputws](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fputs-fputws)
