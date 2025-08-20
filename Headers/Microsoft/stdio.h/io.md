# stdio.h | I/O

## Direct I/O

```C
size_t fread_s (
  void  *buffer,
  size_t size,
  size_t elsize,
  size_t count,
  FILE  *stream
);
```

Microsoft Documentation:

- [fread_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fread-s)

## Character-Based I/O

```C
// fgetchar
int _fgetchar (void);

// fputchar
int _fputchar (int c);
```

Microsoft Documentation:

- [\_fgetchar](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fgetchar-fgetwchar)
- [\_fputchar](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fputchar-fputwchar)
