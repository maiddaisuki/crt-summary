# stdlib.h | String-to-Number

## Functions

```C
long strtol (
  const char *str,
  char      **end,
  int         base
);

unsigned long strtoul (
  const char *str,
  char      **end,
  int         base
);

// C99
long long strtoll (
  const char *str,
  char      **end,
  int         base
);

// C99
unsigned long long strtoull (
  const char *str,
  char      **end,
  int         base
);

// C99
float strtof (
  const char *str,
  char      **end
);

double strtod (
  const char *str,
  char      **end
);

// C99
long double strtold (
  const char *str,
  char      **end
);

int atoi (const char *str);
long atol (const char *str);
double atof (const char *str);
// C99
long long atoll (const char *str);
```

Microsoft Documentation:

- [strtol](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtol-wcstol-strtol-l-wcstol-l)
- [strtoul](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoul-strtoul-l-wcstoul-wcstoul-l)
- [strtoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoll-strtoll-l-wcstoll-wcstoll-l)
- [strtoull](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoull-strtoull-l-wcstoull-wcstoull-l)
- [strtof](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtof-strtof-l-wcstof-wcstof-l)
- [strtod](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtod-strtod-l-wcstod-wcstod-l)
- [strtold](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtold-strtold-l-wcstold-wcstold-l)
- [atoi](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/atoi-atoi-l-wtoi-wtoi-l)
- [atol](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/atol-atol-l-wtol-wtol-l)
- [atoll](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/atoll-atoll-l-wtoll-wtoll-l)
- [atof](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/atof-atof-l-wtof-wtof-l)

## See Also
