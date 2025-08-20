# locale.h | Locale

## Functions

```C
int _configthreadlocale (
  int option
);

_locale_t _get_current_locale (void);

_locale_t _create_locale (
  int         category,
  const char *locale
);

void _free_locale (
  _locale_t locale
);
```

Microsoft Documentation:

- [\_configthreadlocale](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/configthreadlocale)
- [\_get_current_locale](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/get-current-locale)
- [\_create_locale](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/create-locale-wcreate-locale)
- [\_free_locale](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/free-locale)

## Macro Constants

```C
// `option` argument to `_configthreadlocale`
#define _ENABLE_PER_THREAD_LOCALE
#define _DISABLE_PER_THREAD_LOCALE
```
