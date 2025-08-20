# stat.h

## Functions

```C
int _stat32 (const char *filename, struct _stat32 *buffer);
int _wstat32 (const wchar_t *filename, struct _stat32 *buffer);
int _fstat32 (int fd, struct _stat32 *buffer);

int _stat32i64 (const char *filename, struct _stat32i64 *buffer);
int _wstat32i64 (const wchar_t *filename, struct _stat32i64 *buffer);
int _fstat32i64 (int fd, struct _stat32i64 *buffer);

int _stat64i32 (const char *filename, struct _stat64i32 *buffer);
int _wstat64i32 (const wchar_t *filename, struct _stat64i32 *buffer);
int _fstat64i32 (int fd, struct _stat64i32 *buffer);

int _stati64 (const char *filename, struct _stati64 *buffer);
int _wstati64 (const wchar_t *filename, struct _stati64 *buffer);
int _fstati64 (int fd, struct _stati64 *buffer);

int _stat64 (const char *filename, struct _stat64 *buffer);
int _wstat64 (const wchar_t *filename, struct _stat64 *buffer);
int _fstat64 (int fd, struct _stat64 *buffer);
```

Microsoft Documentation:

- [\_[w]stat\*](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/stat-functions)
- [\_fstat\*](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fstat-fstat32-fstat64-fstati64-fstat32i64-fstat64i32)
