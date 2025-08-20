# stdio.h | Streams

## Types

```C
typedef /**/ FILE;
```

## Functions

```C
FILE *fopen (
  const char *filename,
  const char *mode
);

// Annex-K
errno_t fopen_s (
  FILE      **stream,
  const char *filename,
  const char *mode
);

FILE *freopen (
  const char *filename,
  const char *mode,
  FILE *stream
);

// Annex-K
errno_t freopen_s (
  FILE      **stream,
  const char *filename,
  const char *mode,
  FILE       *old
);

int fclose (
  FILE *stream
);

int feof (
  FILE *stream
);

int ferror (
  FILE *stream
);

void clearerr (
  FILE *stream
);
```

Microsoft Documentation:

- [fopen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fopen-wfopen)
- [fopen_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fopen-s-wfopen-s)
- [freopen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/freopen-wfreopen)
- [freopen_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/freopen-s-wfreopen-s)
- [fclose](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fclose-fcloseall)
- [feof](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/feof)
- [ferror](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ferror)
- [clearerr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/clearerr)

## Macro Constants

```C
// Standard streams
#define stdin;
#define stdout;
#define stderr;

// Special Values
#define EOF

// Limits
#define FOPEN_MAX
```

Microsoft Documentation:

- [stdin, stdout, stderr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/stdin-stdout-stderr)
- [EOF](https://learn.microsoft.com/en-us/cpp/c-runtime-library/eof-weof)
- [FOPEN_MAX](https://learn.microsoft.com/en-us/cpp/c-runtime-library/fopen-max-sys-open)
