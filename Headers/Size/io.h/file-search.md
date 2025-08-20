# io.h | File Search

## Functions

```C
intptr_t _findfirst32 (const char *filespec, struct _finddata32_t *fileinfo);
intptr_t _wfindfirst32 (const wchar_t *filespec, struct _wfinddata32_t *fileinfo);

int _findnext32 (intptr_t handle, struct _finddata32_t *fileinfo);
int _wfindnext32 (intptr_t handle, struct _wfinddata32_t *fileinfo);

intptr_t _findfirst64 (const char *filespec, struct _finddata64_t *fileinfo);
intptr_t _wfindfirst64 (const wchar_t *filespec, struct _wfinddata64_t *fileinfo);

int _findnext64 (intptr_t handle, struct _finddata64_t *fileinfo);
int _wfindnext64 (intptr_t handle, struct _wfinddata64_t *fileinfo);

intptr_t _findfirsti64 ( const char *filespec, struct _finddatai64_t *fileinfo);
intptr_t _wfindfirsti64 (const wchar_t *filespec, struct _wfinddatai64_t *fileinfo);

int _findnexti64 (intptr_t handle, struct _finddatai64_t *fileinfo);
int _wfindnexti64 (intptr_t handle, struct _wfinddatai64_t *fileinfo);

intptr_t _findfirst32i64 (const char *filespec, struct _finddata32i64_t *fileinfo);
intptr_t _wfindfirst32i64 (const wchar_t *filespec, struct _wfinddata32i64_t *fileinfo);

int _findnext32i64 (intptr_t handle, struct _finddata32i64_t *fileinfo);
int _wfindnext32i64 (intptr_t handle, struct _wfinddata32i64_t *fileinfo);

intptr_t _findfirst64i32 (const char *filespec, struct _finddata64i32_t *fileinfo);
intptr_t _wfindfirst64i32 (const wchar_t *filespec, struct _wfinddata64i32_t *fileinfo);

int _findnext64i32 (intptr_t handle, struct _finddata64i32_t *fileinfo);
int _wfindnext64i32 (intptr_t handle, struct _wfinddata64i32_t *fileinfo);
```

Microsoft Documentation:

- [\_[w]findfirst\*](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/findfirst-functions)
- [\_[w]findnext\*](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/findnext-functions)
