# stdio.h | Streams

## Functions

```C
// fdopen
FILE *_fdopen (
  int         fd,
  const char *mode
);

// fileno
int _fileno (
  FILE *stream
);

FILE *_popen (
  const char *command,
  const char *mode
);

int _pclose (
  FILE *stream
);
```

Microsoft Documentation:

- [\_fileno](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fileno)
- [\_fdopen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fdopen-wfdopen)
- [\_popen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/popen-wpopen)
- [\_pclose](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/pclose)
