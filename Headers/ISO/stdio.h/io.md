# stdio.h | I/O

## Direct I/O

```C
size_t fread (
  void  *buffer,
  size_t size,
  size_t count,
  FILE  *stream
);

size_t fwrite (
  void  *buffer,
  size_t size,
  size_t count,
  FILE  *stream
);
```

Microsoft Documentation:

- [fread](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fread)
- [fwrite](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fwrite)

## Character-Based I/O

```C
int getchar (void);
int putchar (int c);

int getc (FILE *stream);
int putc (int c, FILE *stream);

int fgetc (FILE *stream);
int fputc (int c, FILE *stream);

int ungetc (int c, FILE *stream);
```

Microsoft Documentation:

- [getchar](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getchar-getwchar)
- [putchar](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/putchar-putwchar)
- [getc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getc-getwc)
- [putc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/putc-putwc)
- [fgetc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fgetc-fgetwc)
- [fputc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fputc-fputwc)
- [ungetc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ungetc-ungetwc)

## String-Based I/O

```C
// No longer provided by CRT
char *gets (
  char *buffer
);;

// Annex-K
char *gets_s (
  char   *buffer,
  rsize_t size
);

int puts (
  const char *str
);

char *fgets (
  char *str,
  int   size,
  FILE *stream
);

int fputs (
  char *str,
  FILE *stream
);
```

Microsoft Documentation:

- [gets](https://learn.microsoft.com/en-us/cpp/c-runtime-library/gets-getws)
- [gets_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/gets-s-getws-s)
- [puts](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/puts-putws)
- [fgets](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fgets-fgetws)
- [fputs](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fputs-fputws)
