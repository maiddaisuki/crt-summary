# stdlib.h | String-to-Number

## Functions

```C
long _strtol_l (const char *str, char **end, int base, _locale_t locale);
long _wcstol_l (const wchar_t *str, wchar_t **end, int base, _locale_t locale);

unsigned long _strtoul_l (const char *str, char **end, int base, _locale_t locale);
unsigned long _wcstoul_l (const wchar_t *str, wchar_t **end, int base, _locale_t locale);

long long _strtoll_l (const char *str, char **end, int base, _locale_t locale);
long long _wcstoll_l (const wchar_t *str, wchar_t **end, int base, _locale_t locale);

unsigned long long _strtoull_l (const char *str, char **end, int base, _locale_t locale);
unsigned long long _wcstoull_l (const wchar_t *str, wchar_t **end, int base, _locale_t locale);

__int64 _strtoi64_l (const char *str, char **end, int base, _locale_t locale);
__int64 _wcstoi64_l (const wchar_t *str, wchar_t **end, int base, _locale_t locale);

unsigned __int64 _strtoui64_l (const char *str, char **end, int base, _locale_t locale);
unsigned __int64 _wcstoui64_l (const wchar_t *str, wchar_t **end, int base, _locale_t locale);

int _atoi_l (const char *str, _locale_t locale);
int _wtoi_l (const wchar_t *str, _locale_t locale);

long _atol_l (const char *str, _locale_t locale);
long _wtol_l (const wchar_t *str, _locale_t locale);

long long _atoll_l (const char *str, _locale_t locale);
long long _wtoll_l (const wchar_t *str, _locale_t locale);

__int64 _atoi64_l (const char *str, _locale_t locale);
__int64 _wtoi64_l (const wchar_t *str, _locale_t locale);

float _strtof_l (const char *str, char **end, _locale_t locale);
float _wcstof_l (const wchar_t *str, wchar_t **end, _locale_t locale);

double _strtod_l (const char *str, char **end, _locale_t locale);
double _wcstod_l (const wchar_t *str, wchar_t **end, _locale_t locale);

long double _strtold_l (const char *str, char **end, _locale_t locale);
long double _wcstold_l (const wchar_t *str, wchar_t **end, _locale_t locale);

double _atof_l (const char *str, _locale_t locale);
double _wtof_l (const wchar_t *str, _locale_t locale);

int _atoflt_l (_CRT_FLOAT *value, char *str, _locale_t locale);
int _atodbl_l (_CRT_DOUBLE *value, char *str, _locale_t locale);
int _atoldbl_l (_CRT_LDOUBLE *value, char *str, _locale_t locale);
```

Microsoft Documentation:

- [\_strtol_l, \_wcstol_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtol-wcstol-strtol-l-wcstol-l)
- [\_strtoul_l, \_wcstoul_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoul-strtoul-l-wcstoul-wcstoul-l)
- [\_strtoll_l, \_wcstoll_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoll-strtoll-l-wcstoll-wcstoll-l)
- [\_strtoull_l, \_wcstoull_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoull-strtoull-l-wcstoull-wcstoull-l)
- [\_strtoi64_l, \_wcstoi64_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoi64-wcstoi64-strtoi64-l-wcstoi64-l)
- [\_strtoui64_l, \_wcstoui64_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtoui64-wcstoui64-strtoui64-l-wcstoui64-l)
- [\_strtof_l, \_wcstof_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtof-strtof-l-wcstof-wcstof-l)
- [\_strtod_l, \_wcstod_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtod-strtod-l-wcstod-wcstod-l)
- [\_strtold_l, \_wcstold_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strtold-strtold-l-wcstold-wcstold-l)
- [\_atoi_l, \_wtoi_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/atoi-atoi-l-wtoi-wtoi-l)
- [\_atol_l, \_wtol_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/atol-atol-l-wtol-wtol-l)
- [\_atoll_l, \_wtoll_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/atoll-atoll-l-wtoll-wtoll-l)
- [\_atoi64_l, \_wtoi64_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/atoi64-atoi64-l-wtoi64-wtoi64-l)
- [\_atof_l, \_wtof_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/atof-atof-l-wtof-wtof-l)
- [\_atofltl_l, \_atodbl_l, \_atoldbl_l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/atodbl-atodbl-l-atoldbl-atoldbl-l-atoflt-atoflt-l)

## See Also
