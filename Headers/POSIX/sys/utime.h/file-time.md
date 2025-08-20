# utime.md

## Types

```C
struct _utimbuf {
  time_t actime;
  time_t modtime;
};
```

## Functions

```C
int _utime (
  const char            *filename,
  const struct _utimbuf *times
);
```

Microsoft Documentation:

- [\_utime](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/utime-utime32-utime64-wutime-wutime32-wutime64)
