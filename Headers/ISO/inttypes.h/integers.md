# inttypes.h

## Types

```C
maxdiv_t {
  intmax_t rem;
  intmax_t qout;
};
```

## Functions

```C
intmax_t imaxabs (
  intmax_t number
);

maxdiv_t imaxdiv (
  intmax_t number,
  intmax_t denominator
);

intmax_t strtoimax (
  const char *str,
  char      **tail,
  int         base
);

uintmax_t strtoumax (
  const char *str,
  char      **tail,
  int         base
);

intmax_t wcstoimax (
  const wchar_t *str,
  wchar_t      **tail,
  int            base
);

uintmax_t wcstoumax (
  const wchar_t *str,
  wchar_t      **tail,
  int            base
);
```

Microsoft Documentation:

- [imaxabs](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/imaxabs)
- [imaxabs](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/imaxdiv)
- [strtoimax, wcstoimax](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoimax-strtoimax-l-wcstoimax-wcstoimax-l)
- [strtoumax, wcstoumax](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoumax-strtoumax-l-wcstoumax-wcstoumax-l)
