# stdlib.h | Filesystem

## Functions

```C
wchar_t *_wfullpath (
  wchar_t       *abs,
  const wchar_t *rel,
  size_t         size
);

void _wmakepath (
  wchar_t       *path,
  const wchar_t *drive,
  const wchar_t *dir,
  const wchar_t *fname,
  const wchar_t *ext
);

errno_t _wmakepath_s (
  wchar_t       *path,
  size_t         size,
  const wchar_t *drive,
  const wchar_t *dir,
  const wchar_t *fname,
  const wchar_t *ext
);

void _wsplitpath (
  const wchar_t *path,
  wchar_t       *drive,
  wchar_t       *dir,
  wchar_t       *fname,
  wchar_t       *ext
);

errno_t _wsplitpath_s (
  const wchar_t *path,
  wchar_t       *drive,
  size_t         drive_size,
  wchar_t       *dir,
  size_t         dir_size,
  wchar_t       *fname,
  size_t         fname_size,
  wchar_t       *ext,
  size_t         ext_size
);

void _wsearchenv (
  const wchar_t *filename,
  const wchar_t *varname,
  wchar_t       *pathname
);

errno_t _wsearchenv_s (
  const wchar_t *filename,
  const wchar_t *varname,
  wchar_t       *pathname,
  size_t         count
);

```

Microsoft Documentation:

- [\_wfullpath](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fullpath-wfullpath)
- [\_wmakepath](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/makepath-wmakepath)
- [\_wmakepath_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/makepath-s-wmakepath-s)
- [\_wsplitpath](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/splitpath-wsplitpath)
- [\_wsplitpath_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/splitpath-s-wsplitpath-s)
- [\_wsearchenv](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/searchenv-wsearchenv)
- [\_wsearchenv_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/searchenv-s-wsearchenv-s)

## See Also
