# stdio.h | Streams

## Global Variables

```C
FILE _iob[_IOB_ENTRIES];
```

Microsoft Documentation:

- [\_iob](https://learn.microsoft.com/en-us/cpp/c-runtime-library/iob)

## Functions

```C
int _getmaxstdio (void);

int _setmaxstdio (
  int max
);

FILE *_fsopen (
  const char *filename,
  const char *mode,
  int         share_flag
);

// fcloseall
int _fcloseall (void);

errno_t clearerr_s (
  FILE *stream
);
```

Microsoft Documentation:

- [\_getmaxstdio](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getmaxstdio)
- [\_setmaxstdio](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/setmaxstdio)
- [\_fsopen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fsopen-wfsopen)
- [\_fcloseall](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fclose-fcloseall)
- [clearerr_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/clearerr-s)

## Macro Constants

```C
#define _SYS_OPEN
```

Microsoft Documentation:

- [\_SYS_OPEN](https://learn.microsoft.com/en-us/cpp/c-runtime-library/fopen-max-sys-open)
