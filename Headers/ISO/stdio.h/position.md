# stdio.h | Stream Position

## Types

```C
typedef /**/ fpos_t;
```

## Functions

```C
long ftell (
  FILE *stream
);

int fseek (
  FILE *stream,
  long  offset,
  int   origin
);

void rewind (
  FILE *stream
);

int fgetpos (
  FILE   *stream,
  fpos_t *pos
);

int fsetpos (
  FILE   *stream,
  fpos_t *pos
);
```

Microsoft Documentation:

- [ftell](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ftell-ftelli64)
- [fseek](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fseek-fseeki64)
- [rewind](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/rewind)
- [fgetpos](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fgetpos)
- [fsetpos](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fsetpos)

## Macro Constants

```C
// `origin` argument to `fseek`
#define SEEK_SET
#define SEEK_CUR
#define SEEK_END
```

Microsoft Documentation:

- [SEEK_SET, SEEK_CUR, SEEK_END](https://learn.microsoft.com/en-us/cpp/c-runtime-library/fseek-lseek-constants)
