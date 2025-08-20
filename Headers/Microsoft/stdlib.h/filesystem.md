# stdlib.h | Filesystem

## Functions

```C
char *_fullpath (
  char       *abs,
  const char *rel,
  size_t      size
);

void _makepath (
  char       *path,
  const char *drive,
  const char *dir,
  const char *fname,
  const char *ext
);

errno_t _makepath_s (
  char       *path,
  size_t      size,
  const char *drive,
  const char *dir,
  const char *fname,
  const char *ext
);

void _splitpath (
  const char *path,
  char       *drive,
  char       *dir,
  char       *fname,
  char       *ext
);

errno_t _splitpath_s (
  const char *path,
  char       *drive,
  size_t      drive_size,
  char       *dir,
  size_t      dir_size,
  char       *fname,
  size_t      fname_size,
  char       *ext,
  size_t      ext_size
);

void _searchenv (
  const char *filename,
  const char *varname,
  char       *pathname
);

errno_t _searchenv_s (
  const char *filename,
  const char *varname,
  char       *pathname,
  size_t      count
);
```

Microsoft Documentation:

- [\_fullpath](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fullpath-wfullpath)
- [\_makepath](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/makepath-wmakepath)
- [\_makepath_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/makepath-s-wmakepath-s)
- [\_splitpath](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/splitpath-wsplitpath)
- [\_splitpath_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/splitpath-s-wsplitpath-s)
- [\_searchenv](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/searchenv-wsearchenv)
- [\_searchenv_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/searchenv-s-wsearchenv-s)

## Macro Constants

```C
// Required buffer size for `_makepath`
#define _MAX_PATH

// Required buffer size for `_splitpath`
#define _MAX_DRIVE
#define _MAX_DIR
#define _MAX_FNAME
#define _MAX_EXT
```

## See Also
