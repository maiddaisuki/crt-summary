# time.h | Calendar Time

## Types

```C
typedef /* scalar */ time_t;

struct tm {
  int tm_sec;
  int tm_min;
  int tm_hour;
  int tm_mday;
  int tm_mon;
  int tm_year;
  int tm_wday;
  int tm_yday;
  int tm_isdst;
}

/**
 * C11
 */

struct timespec {
  time_t tv_sec;
  long   tv_nsec;
}
```

## Functions

```C
time_t time (
  time_t *time
);

double difftime (
  time_t end,
  time_t start
);

struct tm *gmtime (
  const time_t *time
);

// Annex-K
errno_t gmtime_s (
  struct tm    *buffer,
  const time_t *time
);

struct tm *localtime (
  const time_t *time
);

// Annex-K
errno_t localtime_s (
  struct tm    *buffer,
  const time_t *time
);

time_t mktime (
  struct tm *timeptr
);

/**
 * C11
 */

int timespec_get (
  struct timespec *time,
  int              base
);
```

Microsoft Documentation:

- [time](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/time-time32-time64)
- [difftime](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/difftime-difftime32-difftime64)
- [gmtime](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/gmtime-gmtime32-gmtime64)
- [gmtime_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/gmtime-s-gmtime32-s-gmtime64-s)
- [localtime](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/localtime-localtime32-localtime64)
- [localtime_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/localtime-s-localtime32-s-localtime64-s)
- [mktime](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mktime-mktime32-mktime64)
- [timespec_get](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/timespec-get-timespec32-get-timespec64-get1)

## Macro Constants

```C
// `base` argument to `timespec_get`
#define TIME_UTC
```
