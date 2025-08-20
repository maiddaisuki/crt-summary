# timeb.h

## Types

```C
struct _timeb {
  time_t       time;
  /* scalar */ millitm;

  /* scalar */ timezone;
  /* scalar */ dstflag;
}
```

## Functions

```C
void _ftime (
  struct _timeb *timeptr
);
```

Microsoft Documentation:

- [\_ftime](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ftime-ftime32-ftime64)
