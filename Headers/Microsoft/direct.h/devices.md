# direct.h | Devices

## Types

```C
struct _diskfree_t {
  unsigned total_clusters;
  unsigned avail_clusters;
  unsigned sectors_per_cluster;
  unsigned bytes_per_sector;
}
```

## Functions

```C
unsigned long _getdrives (void);

unsigned _getdiskfree (
  int                 drive,
  struct _diskfree_t *driveinfo
);
```

Microsoft Documentation:

- [\_getdrives](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getdrives)
- [\_getdiskfree](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/getdiskfree)
