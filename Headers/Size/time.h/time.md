# time.h | Calendar Time

## Types

```C
typedef /* scalar */ __time32_t;
typedef /* scalar */ __time64_t;

struct _timespec32 {
  __time32_t   tv_sec;
  /* scalar */ tv_nsec;
};

struct _timespec64 {
  __time64_t   tv_sec;
  /* scalar */ tv_nsec;
};
```

## Functions

```C
__time32_t time (__time32_t *time);
__time64_t time (__time64_t *time);

int _timespec32_get (struct _timespec32 *time, int base);
int _timespec64_get (struct _timespec64 *time, int base);

double _difftime32 (__time32_t end, __time32_t start);
double _difftime64 (__time64_t end, __time64_t start);

struct tm *_gmtime32 (const __time32_t *time);
struct tm *_gmtime64 (const __time64_t *time);

errno_t _gmtime32_s (struct tm *buffer, const __time32_t *time);
errno_t _gmtime64_s (struct tm *buffer, const __time64_t *time);

struct tm *_localtime32 (const __time32_t *time);
struct tm *_localtime64 (const __time64_t *time);

errno_t _localtime32_s (struct tm *buffer, const __time32_t *time);
errno_t _localtime64_s (struct tm *buffer, const __time64_t *time);

__time32_t _mkgmtime32 (struct tm *timeptr);
__time64_t _mkgmtime64 (struct tm *timeptr);

__time32_t _mktime32 (struct tm *timeptr);
__time64_t _mktime64 (struct tm *timeptr);
```

Microsoft Documentation:

- [\_time{32,64}](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/time-time32-time64)
- [\_timespec{32,64}\_get](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/timespec-get-timespec32-get-timespec64-get1)
- [\_difftime{32,64}](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/difftime-difftime32-difftime64)
- [\_gmtime{32,64}](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/gmtime-gmtime32-gmtime64)
- [\_gmtime{32,64}\_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/gmtime-s-gmtime32-s-gmtime64-s)
- [\_localtime{32,64}](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/localtime-localtime32-localtime64)
- [\_localtime{32,64}\_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/localtime-s-localtime32-s-localtime64-s)
- [\_mkgmtime{32,64}](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mkgmtime-mkgmtime32-mkgmtime64)
- [\_mktime{32,64}](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mktime-mktime32-mktime64)
