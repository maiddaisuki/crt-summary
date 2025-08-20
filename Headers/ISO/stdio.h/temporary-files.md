# stdio.h | Temporary Files

## Functions

```C
char *tmpnam (
  char *buffer
);

// Annex-K
errno_t tmpnam_s (
  char   *str,
  rsize_t size
);

FILE *tmpfile (void);

// Annex-K
errno_t tmpfile_s (
  FILE **stream
);
```

Microsoft Documentation:

- [tmpnam](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tempnam-wtempnam-tmpnam-wtmpnam)
- [tmpnam_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tmpnam-s-wtmpnam-s)
- [tmpfile](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tmpfile)
- [tmpfile_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tmpfile-s)

## Macro Constants

```C
// Buffer size required for `tmpnam`
#define L_tmpnam

// Annex-K
// Buffer size required for `tmpnam_s`
#define L_tmpnam_s

// Limits
#define TMP_MAX
// Annex-K
// Microsoft: _TMP_MAX_S
#define TMP_MAX_S
```

Microsoft Documentation:

- [L_tmpnam, L_tmpnam_s, TMP_MAX, TMP_MAX_S](https://learn.microsoft.com/en-us/cpp/c-runtime-library/tmp-max-l-tmpnam)
