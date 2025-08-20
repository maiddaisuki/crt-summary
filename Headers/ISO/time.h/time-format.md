# time.h | Time Formatting

## Functions

```C
char *ctime (
  const time_t *time
);

// Annex-K
errno_t ctime_s (
  char         *buffer,
  rsize_t       size,
  const time_t *time
)

char *asctime (
  const struct tm *tm
);

// Annex-K
errno_t asctime_s (
  char            *buffer,
  rsize_t          size,
  const struct tm *tm
)

size_t strftime (
  char            *buffer,
  size_t           size,
  const char      *format,
  const struct tm *tm
);
```

Microsoft Documentation:

- [ctime](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ctime-ctime32-ctime64-wctime-wctime32-wctime64)
- [ctime_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ctime-s-ctime32-s-ctime64-s-wctime-s-wctime32-s-wctime64-s)
- [asctime](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/asctime-wasctime)
- [asctime_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/asctime-s-wasctime-s)
- [strftime](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strftime-wcsftime-strftime-l-wcsftime-l)
