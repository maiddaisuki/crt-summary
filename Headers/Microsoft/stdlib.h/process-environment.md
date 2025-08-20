# stdlib.h | Process Environment

## Global Vairables

```C
int    __argc;
char **__argv;

char *_pgmptr;
```

Microsoft Documentation:

- [\_\_argc, \_\_argv](https://learn.microsoft.com/en-us/cpp/c-runtime-library/argc-argv-wargv)
- [\_pgmptr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/pgmptr-wpgmptr)

## Functions

```C
errno_t _get_pgmptr (
  char **address
);
```

Microsoft Documentation:

- [\_get_pgmptr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/get-pgmptr)

## See Also
