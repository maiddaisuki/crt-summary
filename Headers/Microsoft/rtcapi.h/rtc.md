# rtcapi.h | RTC

## Types

```C
typedef /* integer */ _RTC_ErrorNumber;

typedef int (* _RTC_error_fn) (
  int,
  const char *,
  int,
  const char *,
  const char *,
  ...
);

typedef int (* _RTC_error_fnW) (
  int,
  const wchar_t *,
  int,
  const wchar_t *,
  const wchar_t *,
  ...
);
```

## Functions

```C
int _RTC_NumError (void);

char * _RTC_GetErrDesc (
  _RTC_ErrorNumber error_number
);

int _RTC_SetErrorType (
  _RTC_ErrorNumber error_number,
  int              error_type
);

_RTC_error_fn _RTC_SetErrorFunc (
  _RTC_error_fn func
);

_RTC_error_fnW _RTC_SetErrorFuncW (
  _RTC_error_fnW func
);
```

Microsoft Documentation:

- [\_RTC_NumError](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/rtc-numerrors)
- [\_RTC_GetErrDesc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/rtc-geterrdesc)
- [\_RTC_SetErrorType](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/rtc-seterrortype)
- [\_RTC_SetErrorFunc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/rtc-seterrorfunc)
- [\_RTC_SetErrorFuncW](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/rtc-seterrorfuncw)

## Macro Constants

```C
// `error_type` argument to `_RTC_SetErrorType`
#define _RTC_ERRTYPE_IGNORE
```
