# timeb.h

## Types

```C
struct _timeb32 {
  __time32_t   time;
  /* scalar */ millitm;

  /* scalar */ timezone;
  /* scalar */ dstflag;
}

struct _timeb64 {
  __time64_t   time;
  /* scalar */ millitm;

  /* scalar */ timezone;
  /* scalar */ dstflag;
}
```

## Functions

```C
void _ftime32 (struct _timeb32 *timeptr);
void _ftime64 (struct _timeb64 *timeptr);

void _ftime32_s (struct _timeb32 *timeptr);
void _ftime64_s (struct _timeb64 *timeptr);
```

Microsoft Documentation:

- [\_ftime{32|64}](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ftime-ftime32-ftime64)
- [\_ftime{32|64}\_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ftime-s-ftime32-s-ftime64-s)
