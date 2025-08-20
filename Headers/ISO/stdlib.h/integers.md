# stdlib.h | Integers

## Types

```C
div_t {
  int rem;
  int qout;
}

ldiv_t {
  long rem;
  long qout;
}

// C99
lldiv_t {
  long rem;
  long qout;
}
```

## Functions

```C
int abs (
  int n
)

long labs (
  long n
)

div_t div (
  int num,
  int denom
);

ldiv_t ldiv (
  long num,
  long denom
);

/**
 * C99
 */

long long llabs (
  long long n
)

lldiv_t lldiv (
  long long num,
  long long denom
);
```

Microsoft Documentation:

- [abs, labs, llabs](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/abs-labs-llabs-abs64)
- [div, ldiv, lldiv](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/div)
