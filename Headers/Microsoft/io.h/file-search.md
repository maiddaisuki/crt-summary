# io.h | File Search

## Types

```C
typedef /* integer */ _fsize_t;

_finddata_t {
  unsigned attrib;
  time_t   time_create;
  time_t   time_acess;
  time_t   time_write;
  _fsize_t size;
  char     name[_MAX_PATH];
}
```

## Functions

```C
intptr_t _findfirst (
  const char         *wildcard,
  struct _finddata_t *fileinfo
);

int _findnext (
  intptr_t            handle,
  struct _finddata_t *fileinfo
);

int _findclose (
  intptr_t handle
);
```

Microsoft Documentation:

- [\_findfirst](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/findfirst-functions)
- [\_findnext](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/findnext-functions)
- [\_findclose](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/findclose)

## Macro Constants

```C
// `_finddata_t.attrib` bits
#define _A_ARCH
#define _A_HIDDEN
#define _A_NORMAL
#define _A_RDONLY
#define _A_SUBDIR
#define _A_SYSTEM
```

Microsoft Documentation:

- [\_A\_\*](https://learn.microsoft.com/en-us/cpp/c-runtime-library/file-attribute-constants) Constants.
