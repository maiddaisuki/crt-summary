# stdlib.h | Process Environment

## Global Vairables

```C
wchar_t **__wargv;
wchar_t  *_wpgmptr;
```

Microsoft Documentation:

- [\_\_argc, \_\_argv](https://learn.microsoft.com/en-us/cpp/c-runtime-library/argc-argv-wargv)
- [\_pgmptr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/pgmptr-wpgmptr)

## Functions

```C
errno_t _get_wpgmptr (
  wchar_t **address
);
```

Microsoft Documentation:

- [\_get_wpgmptr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/get-wpgmptr)

## See Also
