# io.h | I/O on File Descriptors

## Functions

```C
// eof
int _eof (
  int fd
);

int _commit (
  int fd
);

__int64 _telli64 (
  int fd
);

__int64 _lseeki64 (
  int     fd,
  __int64 offset,
  int     origin
);

long _filelength (
  int fd
);

__int64 _filelengthi64 (
  int fd
);

// chsize
int _chsize (
  int  fd,
  long size
);

int _chsize_s (
  int     fd,
  __int64 size
);

// locking
int _locking (
  int  fd,
  int  mode,
  long nbytes
);
```

Microsoft Documentation:

- [\_eof](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/eof)
- [\_commit](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/commit)
- [\_telli64](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tell-telli64)
- [\_lseeki64](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/lseek-lseeki64)
- [\_filelength, \_filelengthi64](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/filelength-filelengthi64)
- [\_chsize](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/chsize)
- [\_chsize_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/chsize-s)
- [\_locking](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/locking)
