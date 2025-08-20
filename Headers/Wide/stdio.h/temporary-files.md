# stdio.h | Temporary Files

## Functions

```C
wchar_t *_wtmpnam (
  wchar_t *str
);

errno_t _wtmpnam_s (
  wchar_t *str,
  size_t   size
);

wchar_t *_wtempnam(
   const wchar_t *dir,
   const wchar_t *prefix
);
```

Microsoft Documentation:

- [\_wtmpnam](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tempnam-wtempnam-tmpnam-wtmpnam)
- [\_wtmpnam_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tmpnam-s-wtmpnam-s)
- [\_wtempnam](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tempnam-wtempnam-tmpnam-wtmpnam)
