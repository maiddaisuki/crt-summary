# conio.h | I/O

## Character-Based I/O

```C
// kbhit
int _kbhit (void);

// getch
int _getch (void);

// getche
int _getche (void);

// putch
int _putch (int ch);

// ungetch
int _ungetch (int ch)
```

Microsoft Documentation:

- [\_kbhit](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/kbhit)
- [\_getch](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getch-getwch)
- [\_getche](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getch-nolock-getwch-nolock)
- [\_putch](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getche-getwche)
- [\_ungetch](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getche-nolock-getwche-nolock)

## String-Based I/O

```C
// No longer provided by CRT
// cgets
char *_cgets (
  char *buffer
);

errno_t *_cgets_s (
  char   *buffer,
  size_t  size,
  size_t *read
);

// cputs
int _cputs (
  const char *str
);
```

Microsoft Documentation:

- [\_cgets](https://learn.microsoft.com/en-us/cpp/c-runtime-library/cgets-cgetws)
- [\_cgets_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cgets-s-cgetws-s)
- [\_cputs](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cputs-cputws)
