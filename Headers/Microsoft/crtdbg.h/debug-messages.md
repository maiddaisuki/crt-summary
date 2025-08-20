# crtdbg.h | Debug Messages

## Types

```C
int (* _CRT_REPORT_HOOK) (int, char *, int *)
int (* _CRT_REPORT_HOOKW) (int, wchar_t *, int *);
```

## Functions

```C
int _CrtSetReportMode (
  int report_type,
  int report_mode
);

_HFILE _CrtSetReportFile (
  int    report_type,
  _HFILE file
);

int _CrtDbgReport (
  int         report_type,
  const char *filename,
  int         linenumber,
  const char *modulename,
  const char *format,
  ...
);

int _CrtDbgReportW (
  int            report_type,
  const wchar_t *filename,
  int            linenumber,
  const wchar_t *modulename,
  const wchar_t *format,
  ...
);

_CRT_REPORT_HOOK _CrtGetReportHook (void);

_CRT_REPORT_HOOK _CrtSetReportHook (
  _CRT_REPORT_HOOK func
);

_CRT_REPORT_HOOK _CrtSetReportHook2 (
  int              mode,
  _CRT_REPORT_HOOK func
);

_CRT_REPORT_HOOKW _CrtSetReportHookW2 (
  int               mode,
  _CRT_REPORT_HOOKW func
);
```

Microsoft Documentation:

- [\_CrtSetReportMode](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtsetreportmode)
- [\_CrtSetReportFile](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtsetreportfile)
- [\_CrtDbgReport[W]](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtdbgreport-crtdbgreportw)
- [\_CrtGetReportHook](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtgetreporthook)
- [\_CrtSetReportHook](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtsetreporthook)
- [\_CrtSetReportHook[W]2](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtsetreporthook2-crtsetreporthookw2)

## Macro Constants

```C
// `report_type` argument
#define _CRT_WARN
#define _CRT_ERROR
#define _CRT_ASSERT

// `report_mode` argument to `_CrtSetReportMode`
#define _CRTDBG_REPORT_MODE
#define _CRTDBG_MODE_DEBUG
#define _CRTDBG_MODE_FILE
#define _CRTDBG_MODE_WNDW

// `file` argument to `_CrtSetReportFile`
#define _CRTDBG_FILE_REPORT
#define _CRTDBG_FILE_STDOUT
#define _CRTDBG_FILE_STDERR

// `mode` argument to `_CrtSetReportHook[W]2`
#define _CRT_RPTHOOK_INSTALL
#define _CRT_RPTHOOK_REMOVE
```

## Macros

```C
_RPT0(int report_type, const char *format);
_RPT1(int report_type, const char *format, ...);
_RPT2(int report_type, const char *format, ...);
_RPT3(int report_type, const char *format, ...);
_RPT4(int report_type, const char *format, ...);

_RPTF0(int report_type, const char *format);
_RPTF1(int report_type, const char *format, ...);
_RPTF2(int report_type, const char *format, ...);
_RPTF3(int report_type, const char *format, ...);
_RPTF4(int report_type, const char *format, ...);

_RPTW0(int report_type, const wchar_t *format);
_RPTW1(int report_type, const wchar_t *format, ...);
_RPTW2(int report_type, const wchar_t *format, ...);
_RPTW3(int report_type, const wchar_t *format, ...);
_RPTW4(int report_type, const wchar_t *format, ...);

_RPTFW0(int report_type, const wchar_t *format);
_RPTFW1(int report_type, const wchar_t *format, ...);
_RPTFW2(int report_type, const wchar_t *format, ...);
_RPTFW3(int report_type, const wchar_t *format, ...);
_RPTFW4(int report_type, const wchar_t *format, ...);
```

Microsoft Documentation:

- [\_RPT\*](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/rpt-rptf-rptw-rptfw-macros)
