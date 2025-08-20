# time.h | Calendar Type

## Functions

```C
time_t _mkgmtime (
  struct tm *timeptr
);

errno_t _get_tzname (
  size_t *retval,
  char   *tzname,
  size_t  size,
  int     index
);

errno_t _get_timezone (
  long *seconds
);

errno_t _get_daylight (
 int *hours
);

errno_t _get_dstbias (
  long *seconds
);
```

Microsoft Documentation:

- [\_mkgmtime](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mkgmtime-mkgmtime32-mkgmtime64)
- [\_get_tzname](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/get-tzname)
- [\_get_timezone](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/get-timezone)
- [\_get_daylight](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/get-daylight)
- [\_get_dstbias](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/get-dstbias)
