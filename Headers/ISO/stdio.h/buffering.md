# stdio.h | Buffering

## Functions

```C
int setvbuf (
  FILE  *stream,
  char  *buffer,
  int    mode,
  size_t size
);

void setbuf (
  FILE *stream,
  char *buffer
);

int fflush (
  FILE *stream
);
```

Microsoft Documentation:

- [setvbuf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/setvbuf)
- [setbuf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/setbuf)
- [fflush](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fflush)

## Macro Constants

```C
// Default buffer size
#define BUFSIZ

// `mode` argument to `stevbuf`
#define _IOFBF
#define _IOLBF
#define _IONBF
```

Microsoft Documentation:

- [BUFSIZ](https://learn.microsoft.com/en-us/cpp/c-runtime-library/bufsiz)
- [\_IOFBF, \_IOLBF, \_IONBF](https://learn.microsoft.com/en-us/cpp/c-runtime-library/setvbuf-constants)
