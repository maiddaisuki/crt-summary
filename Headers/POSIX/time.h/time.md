# time.h | Calendar Time

## Global Variables

```C
char *_tzname[2];
int   _daylight;
long  _timezone;
// Microsoft
long  _dstbias;
```

Microsoft Documentation:

- [\_tzname, \_daylight, \_timezone, \_dstbias](https://learn.microsoft.com/en-us/cpp/c-runtime-library/daylight-dstbias-timezone-and-tzname)

## Functions

```C
// tzset
void _tzset (void);
```

Microsoft Documentation:

- [\_tzset](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tzset)
