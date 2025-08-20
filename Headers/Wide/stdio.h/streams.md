# stdio.h | Streams

## Functions

```C
FILE *_wfopen (
  const wchar_t *filename,
  const wchar_t *mode
);

errno_t _wfopen_s (
  FILE         **stream,
  const wchar_t *filename,
  const wchar_t *mode
);

FILE *_wfreopen (
  FILE          *stream,
  const wchar_t *filename,
  const wchar_t *mode
);

errno_t _wfreopen_s (
  FILE         **stream,
  const wchar_t *filename,
  const wchar_t *mode,
  FILE          *old
);

FILE *_wfsopen (
  const wchar_t *filename,
  const wchar_t *mode,
  int            share_flag
);

FILE *_wfdopen (
  int            fd,
  const wchar_t *mode
);

FILE *_wpopen (
  const wchar_t *command,
  const wchar_t *mode
);
```

Microsoft Documentation:

- [\_wfopen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fopen-wfopen)
- [\_wfopen_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fopen-s-wfopen-s)
- [\_wfreopen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/freopen-wfreopen)
- [\_wfreopen_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/freopen-s-wfreopen-s)
- [\_wfsopen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fsopen-wfsopen)
- [\_wfdopen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fdopen-wfdopen)
- [\_wpopen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/popen-wpopen)
