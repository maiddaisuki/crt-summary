# crtdbg.h | Memory Debug Features

## Functions

```C
long _CrtSetBreakAlloc (
  long number
);

int _CrtSetDbgFlag (
  int flag
);

size_t _CrtSetDebugFillThreshold (
  size_t size
);

int _CrtCheckMemory (void);
int _CrtDumpMemoryLeaks (void);

int _CrtIsMemoryBlock (
  const void  *data,
  unsigned int size,
  long        *request_number,
  char       **filename,
  int         *linenumber
);

int _CrtReportBlockType (
  const void *address
);

void _CrtDoForAllClientObjects (
  void (* func) (void *, void*),
  void *context
);

/**
 * Following functions behave differently starting with Visual Studio 2010.
 */

int _CrtIsValidHeapPointer (
  const void *address
);

int _CrtIsValidPointer (
  const void  *address,
  unsigned int size,
  int          access
);
```

Microsoft Documentation:

- [\_CrtSetBreakAlloc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtsetbreakalloc)
- [\_CrtSetDbgFlag](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtsetdbgflag)
- [\_CrtSetDebugFillThreshold](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtsetdebugfillthreshold)
- [\_CrtCheckMemory](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtcheckmemory)
- [\_CrtDumpMemoryLeaks](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtdumpmemoryleaks)
- [\_CrtIsMemoryBlock](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtismemoryblock)
- [\_CrtReportBlockType](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtreportblocktype)
- [\_CrtDoForAllClientObjects](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtdoforallclientobjects)
- [\_CrtIsValidHeapPointer](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtisvalidheappointer)
- [\_CrtIsValidPointer](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtisvalidpointer)

## Macros

```C
_BLOCK_TYPE(block_type);
_BLOCK_SUBTYPE(block_type);
```

## Macro Constants

```C
// `flag` argument to `_CrtSetDbgFlag`
#define _CRTDBG_REPORT_FLAG

#define _CRTDBG_ALLOC_MEM_DF
#define _CRTDBG_CHECK_ALWAYS_DF
#define _CRTDBG_CHECK_CRT_DF
#define _CRTDBG_DELAY_FREE_NEN_DF
#define _CRTDBG_LEAK_CHECK_DF

#define _CRTDBG_CHECK_DEFAULT_DF
#define _CRTDBG_CHECK_EVERY_16_DF
#define _CRTDBG_CHECK_EVERY_128_DF
#define _CRTDBG_CHECK_EVERY_1024_DF
```
