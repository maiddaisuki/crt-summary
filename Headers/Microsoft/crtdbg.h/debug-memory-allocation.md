# crtdbg.h | Memory State

## Allocation Hook

### Types

```C
int (* _CRT_ALLOC_HOOK) (
  int         alloc_type,
  void       *address,
  size_t      size,
  int         block_type,
  long        request_number,
  const char *filename,
  int         linenumber
);
```

### Functions

```C
_CRT_ALLOC_HOOK _CrtGetAllocHook (void);

_CRT_ALLOC_HOOK _CrtSetAllocHook (
  _CRT_ALLOC_HOOK func
);
```

Microsoft Documentation:

- [\_CrtGetAllocHook](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtgetallochook)
- [\_CrtSetAllocHook](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/crtsetallochook)

### Macro Constants

```C
// `alloc_type` argument
#define _HOOK_ALLOC
#define _HOOK_REALLOC
#define _HOOK_FREE

// `block_type` argument
#define _CLIENT_BLOCK
#define _NORMAL_BLOCK
```

## Debug Versions of Library Functions

```C
void *_malloc_dbg (size_t size, int type, const char *filename, int linenumber);
void *_calloc_dbg (size_t count, size_t size, int type, const char *filename, int linenumber);
void *_realloc_dbg (void *memblock, size_t size, int type, const char *filename, int linenumber);
void *_recalloc_dbg (void *memblock, size_t size, int type, const char *filename, int linenumber);
size_t _expand_dbg (void *memblock, size_t size);
void _free_dbg (void *memblock, int type);
size_t _msize_dbg (void *memblock, int type, int type, const char *filename, int linenumber);

void *_aligned_malloc_dbg (size_t size, size_t alignment, const char *filename, int linenumber);
void *_aligned_offset_malloc_dbg (size_t size, size_t alignment, size_t offset, const char *filename, int linenumber);
void *_aligned_realloc_dbg (void *memblock, size_t size, size_t alignment, const char *filename, int linenumber);
void *_aligned_offset_realloc_dbg (void *memblock, size_t size, size_t alignment, size_t offset, const char *filename, int linenumber);
void *_aligned_recalloc_dbg (void *memblock, size_t num, size_t size, size_t alignment, const char *filename, int linenumber);
void *_aligned_offset_recalloc_dbg (void *memblock, size_t num, size_t size, size_t alignment, size_t offset, const char *filename, int linenumber);
void _aligned_free_dbg (void *memblock);
size_t _aligned_msize_dbg (void *memblock, size_t alignment, size_t offset);

char *_strdup_dbg (const char *string, int type, const char *filename, int linenumber);
wchar_t *_wcsdup_dbg (const wchar_t *string, int type, const char *filename, int linenumber);

errno_t _dupenv_s_dbg (char **buffer, size_t *size, const char *varname, int block_type, const char *filename, int linenumber);
errno_t _wdupenv_s_dbg (wchar_t **buffer, size_t *size, const wchar_t *varname, int block_type, const char *filename, int linenumber);

char *_getcwd_dbg (char *buffer, int maxlen, int block_type, const char *filename, int linenumber);
wchar_t *_wgetcwd_dbg (wchar_t *buffer, int maxlen, int block_type, const char *filename, int linenumber);

char *_getdcwd_dbg (int drive, char *buffer, int maxlen, int block_type, const char *filename, int linenumber);
wchar_t *_wgetdcwd_dbg (int drive, wchar_t *buffer, int maxlen, int block_type, const char *filename, int linenumber);

char *_fullpath_dbg (char *abs, const char *rel, size_t max, int block_type, const char *filename, int linenumber);
wchar_t *_wfullpath_dbg (wchar_t *abs, const wchar_t *rel, size_t max, int block_type, const char *filename, int linenumber);

char *_tempnam_dbg (const char *dir, const char *prefix, int block_type, const char *filename, int linenumber);
wchar_t *_wtempnam_dbg (const wchar_t *dir, const wchar_t *prefix, int block_type, const char *filename, int linenumber);
```

Microsoft Documentation:

- [\_malloc_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/malloc-dbg)
- [\_calloc_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/calloc-dbg)
- [\_realloc_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/realloc-dbg)
- [\_recalloc_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/recalloc-dbg)
- [\_expand_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/expand-dbg)
- [\_free_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/free-dbg)
- [\_msize_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/msize-dbg)
- [\_aligned_malloc_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-malloc-dbg)
- [\_aligned_offset_malloc_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-offset-malloc-dbg)
- [\_aligned_realloc_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-realloc-dbg)
- [\_aligned_offset_realloc_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-offset-realloc-dbg)
- [\_aligned_recalloc_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-recalloc-dbg)
- [\_aligned_offset_recalloc_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-offset-recalloc-dbg)
- [\_aligned_free_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-free-dbg)
- [\_aligned_msize_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/aligned-msize-dbg)
- [\_strdup_dbg, \_wcsdup_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/strdup-dbg-wcsdup-dbg)
- [\_dupenv_s_dbg, \_wdupenv_s_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/dupenv-s-dbg-wdupenv-s-dbg)
- [\_getcwd_dbg, \_wgetcwd_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getcwd-dbg-wgetcwd-dbg)
- [\_getdcwd_dbg, \_wgetdcwd_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getdcwd-dbg-wgetdcwd-dbg)
- [\_fullpath_dbg, \_wfullpath_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fullpath-dbg-wfullpath-dbg)
- [\_tempnam_dbg, \_wtempnam_dbg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tempnam-dbg-wtempnam-dbg)
