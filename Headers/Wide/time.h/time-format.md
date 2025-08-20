# time.h | Time Formatting

## Functions

```C
wchar_t *_wctime (
  const time_t *time
);

errno_t _wctime_s (
  wchar_t      *buffer,
  size_t        size,
  const time_t *time
);

wchar_t *_wasctime (
  const struct tm *tm
);

errno_t _wasctime_s (
  wchar_t         *buffer,
  size_t           size,
  const struct tm *tm
);

wchar_t *_wstrdate (
  wchar_t *datestr
);

errno_t _wstrdate_s (
  wchar_t *datestr,
  size_t   size
);

wchar_t *_wstrtime (
  wchar_t *datestr
);

errno_t _wstrtime_s (
  wchar_t *datestr,
  size_t   size
);
```

Microsoft Documentation:

- [\_wctime](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ctime-ctime32-ctime64-wctime-wctime32-wctime64)
- [\_wctime_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ctime-s-ctime32-s-ctime64-s-wctime-s-wctime32-s-wctime64-s)
- [\_wasctime](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/asctime-wasctime)
- [\_wasctime_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/asctime-s-wasctime-s)
- [\_wstrdate](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strdate-wstrdate)
- [\_wstrdate_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strdate-s-wstrdate-s)
- [\_wstrtime](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtime-wstrtime)
- [\_wstrtime_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtime-s-wstrtime-s)
