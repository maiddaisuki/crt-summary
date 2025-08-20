# crtdbg.h | Memory State

## Types

```C
typedef /**/ _CrtMemState;

void (__cdecl* _CRT_DUMP_CLIENT) (void *, size_t);
```

## Functions

```C
void _CrtMemCheckpoint (
  _CrtMemState *state
);

int _CrtMemDifference (
  _CrtMemState       *state,
  const _CrtMemState *old,
  const _CrtMemState *new
);

void _CrtMemDumpAllObjectsSince (
  const _CrtMemState *state
);

void _CrtMemDumpStatistics (
  const _CrtMemState *state
);

_CRT_DUMP_CLIENT _CrtGetDumpClient (void);

_CRT_DUMP_CLIENT _CrtSetDumpClient (
  _CRT_DUMP_CLIENT func
);
```

Microsoft Documentation:

- [\_CrtMemCheckpoint](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtmemcheckpoint)
- [\_CrtMemDifference](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtmemdifference)
- [\_CrtMemDumpAllObjectsSince](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtmemdumpallobjectssince)
- [\_CrtMemDumpStatistics](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtmemdumpstatistics)
- [\_CrtGetDumpClient](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtgetdumpclient)
- [\_CrtSetDumpClient](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtsetdumpclient)
