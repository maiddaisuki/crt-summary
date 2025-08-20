# setjmp.h

## Types

```C
typedef /**/ jmp_buf;
```

## Functions

```C
int setjmp (
  jmp_buf env
);

int longjmp (
  jmp_buf env,
  int     retval
);
```

Microsoft Documentation:

- [setjmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/setjmp)
- [longjmp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/longjmp)
