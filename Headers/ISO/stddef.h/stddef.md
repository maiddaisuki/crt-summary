# stddef.h

CRT does not declare `max_align_t` added in C11.

## Types

```C
typedef /* integer */ size_t;
typedef /* integer */ ptrdiff_t;

// Annex-K
typedef /* integer */ rsize_t;
```

## Macro Constants

```C
#define NULL
```

Microsoft Documentation:

- [NULL](https://learn.microsoft.com/en-us/cpp/c-runtime-library/null-crt)

## Macros

```C
size_t offsetof (type, member);
```

Microsoft Documentation:

- [offsetof](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/offsetof-macro)
