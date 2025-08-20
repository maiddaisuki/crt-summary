# wchar.h | Unlocked I/O

## Character-Based I/O

```C
wint_t _getwchar_nolock (void);
wint_t _putwchar_nolock (wint_t c);

wint_t _getwc_nolock (FILE *stream);
wint_t _putwc_nolock (wint_t c, FILE *stream);

wint_t _fgetwc_nolock (FILE *stream);
wint_t _fputwc_nolock (wint_t c, FILE *stream);

wint_t _ungetwc_nolock (wint_t c, FILE *stream);
```

Microsoft Documentation:

- [\_getwchar_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getchar-nolock-getwchar-nolock)
- [\_putwchar_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/putchar-nolock-putwchar-nolock)
- [\_getwc_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getc-nolock-getwc-nolock)
- [\_putwc_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/putc-nolock-putwc-nolock)
- [\_fgetwc_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fgetc-nolock-fgetwc-nolock)
- [\_fputwc_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fputc-nolock-fputwc-nolock)
- [\_ungetwc_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ungetc-nolock-ungetwc-nolock)
