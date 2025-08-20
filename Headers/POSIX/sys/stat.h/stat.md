# stat.h

## Types

```C
struct _stat {
  dev_t st_dev;
  dev_t st_rdev;
  ino_t st_ino;
  /* scalar */ st_nlink;
  /* scalar */ st_size;

  /* scalar */ st_gid;
  /* scalar */ st_uid;
  /* scalar */ st_mode;

  time_t st_atime;
  time_t st_ctime;
  time_t st_mtime;
}
```

## Functions

```C
// stat
int _stat (
  const char   *filename,
  struct _stat *buffer
);

// fstat
int _fstat (
  int           fd,
  struct _stat *buffer
);
```

Microsoft Documentation:

- [\_stat](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/stat-functions)
- [\_fstat](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fstat-fstat32-fstat64-fstati64-fstat32i64-fstat64i32)

## Macro Constants

```C
// Access Mode Bits
#define _S_IREAD
#define _S_IWRITE
#define _S_IEXEC

// File Type Bits
#define _S_FMT

#define _S_IFCHR
#define _S_IFDIR
#define _S_IFREG
```

Microsoft Documentation:

- [\_S\_\*](https://learn.microsoft.com/en-us/cpp/c-runtime-library/stat-structure-st-mode-field-constants) constants.
