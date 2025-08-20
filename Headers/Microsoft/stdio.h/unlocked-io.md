# stdio.h | Unlocked I/O

## Streams

```C
int _fclose_nolock (
  FILE *stream
);

int _fflush_nolock (
  FILE *stream
);

long _ftell_nolock (
  FILE *stream
);

long _fseek_nolock (
  FILE *stream,
  long  offset,
  int   origin
);

__int64 _ftelli64_nolock (
  FILE *stream
);

__int64 _fseeki64_nolock (
  FILE   *stream,
  __int64 offset,
  int     origin
);

void _lock_file (
  FILE *stream
);

void _unlock_file (
  FILE *stream
);
```

Microsoft Documentation:

- [\_fclose_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fclose-nolock)
- [\_fflush_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fflush-nolock)
- [\_ftell_nolock, \_ftelli64_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ftell-nolock-ftelli64-nolock)
- [\_fseek_nolock, \_fseeki64_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fseek-nolock-fseeki64-nolock)
- [\_lock_file](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/lock-file)
- [\_unlock_file](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/unlock-file)

## Direct I/O

```C
size_t _fread_nolock (
  void  *buffer,
  size_t size,
  size_t count,
  FILE  *stream
);

size_t _fread_nolock_s (
  void  *buffer,
  size_t size,
  size_t elsize,
  size_t count,
  FILE  *stream
);

size_t _fwrite_nolock (
  void  *buffer,
  size_t size,
  size_t count,
  FILE  *stream
);
```

Microsoft Documentation:

- [\_fread_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fread-nolock)
- [\_fread_nolock_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fread-nolock-s2)
- [\_fwrite_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fwrite-nolock)

## Character-Based I/O

```C
int _getchar_nolock (void);
int _putchar_nolock (int c);

int _getc_nolock (FILE *stream);
int _putc_nolock (int c, FILE *stream);

int _fgetc_nolock (FILE *stream);
int _fputc_nolock (int c, FILE *stream);

int _ungetc_nolock (int c, FILE *stream);
```

Microsoft Documentation:

- [\_getchar_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getchar-nolock-getwchar-nolock)
- [\_putchar_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/putchar-nolock-putwchar-nolock)
- [\_getc_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getc-nolock-getwc-nolock)
- [\_putc_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/putc-nolock-putwc-nolock)
- [\_fgetc_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fgetc-nolock-fgetwc-nolock)
- [\_fputc_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fputc-nolock-fputwc-nolock)
- [\_ungetc_nolock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ungetc-nolock-ungetwc-nolock)
