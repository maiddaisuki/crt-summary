# time.h

## Functions

```C
char *ctime32 (const __time32_t *time);
wchar_t *_wctime32 (const __time32_t *time);

char *ctime64 (const __time64_t *time);
wchar_t *_wctime64 (const __time64_t *time);

errno_t _ctime32_s (char *buffer, size_t size, const __time32_t *time);
errno_t _wctime32_s (wchar_t *buffer, size_t size, const __time32_t *time);

errno_t _ctime64_s (char *buffer, size_t size, const __time64_t *time);
errno_t _wctime64_s (wchar_t *buffer, size_t size, const __time64_t *time);
```

Microsoft Documentation:

- [\_[w]ctime{32,64}](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ctime-ctime32-ctime64-wctime-wctime32-wctime64)
- [\_[w]ctime{32,64}\_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ctime-s-ctime32-s-ctime64-s-wctime-s-wctime32-s-wctime64-s)
