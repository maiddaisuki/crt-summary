# wchar.h | String-to-Number

## Functions

```C
long wcstol (
  const wchar_t *wcs,
  wchar_t      **tail,
  int            base
);

unsigned long wcstoul (
  const wchar_t *wcs,
  wchar_t      **tail,
  int            base
);

// C99
long long wcstoll (
  const wchar_t *wcs,
  wchar_t      **tail,
  int            base
);

// C99
unsigned long long wcstoull (
  const wchar_t *wcs,
  wchar_t      **tail,
  int            base
);

// C99
float wcstof (
  const wchar_t *wcs,
  wchar_t      **tail
);

double wcstod (
  const wchar_t *wcs,
  wchar_t      **tail
);

// C99
long double wcstold (
  const wchar_t *wcs,
  wchar_t      **tail
);
```

Microsoft Documentation:

- [wcstol](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtol-wcstol-strtol-l-wcstol-l)
- [wcstoul](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoul-strtoul-l-wcstoul-wcstoul-l)
- [wcstoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoll-strtoll-l-wcstoll-wcstoll-l)
- [wcstoull](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoull-strtoull-l-wcstoull-wcstoull-l)
- [wcstof](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtof-strtof-l-wcstof-wcstof-l)
- [wcstod](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtod-strtod-l-wcstod-wcstod-l)
- [wcstold](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtold-strtold-l-wcstold-wcstold-l)
