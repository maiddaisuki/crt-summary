# utime.md

## Types

```C
struct _utimbuf32 {
  __time32_t actime;
  __time32_t modtime;
}

struct _utimbuf64 {
  __time64_t actime;
  __time64_t modtime;
}
```

## Functions

```C
int _utime32 (const char *filename, const struct _utimbuf32 *times);
int _wutime32 (const wchar_t *filename, const struct _utimbuf32 *times);
int _futime32 (int fd, const struct _utimbuf32 *times);

int _utime64 (const char *filename, const struct _utimbuf64 *times);
int _futime64 (int fd, const struct _utimbuf64 *times);
int _wutime64 (const wchar_t *filename, const struct _utimbuf64 *times);
```

Microsoft Documentation:

- [\_[w]utime{32|64}](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/utime-utime32-utime64-wutime-wutime32-wutime64)
- [\_futime{32|64}](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/futime-futime32-futime64)
