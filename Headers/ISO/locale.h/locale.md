# locale.h | Locale

## Functions

```C
char *setlocale (
  int         category,
  const char *locale
);
```

Microsoft Documentation:

- [setlocale](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/setlocale-wsetlocale)

## Macro Constants

```C
// bits used with `category` argument to `setlocale`
#define LC_COLLATE
#define LC_CTYPE
#define LC_MONETARY
#define LC_NUMERIC
#define LC_TIME

#define LC_ALL
```
