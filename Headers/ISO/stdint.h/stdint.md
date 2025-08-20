# stdint.h

## Types

```C
typedef /* integer */ int8_t;
typedef /* integer */ int16_t;
typedef /* integer */ int32_t;
typedef /* integer */ int64_t;

typedef /* integer */ uint8_t;
typedef /* integer */ uint16_t;
typedef /* integer */ uint32_t;
typedef /* integer */ uint64_t;

typedef /* integer */ int_least8_t;
typedef /* integer */ int_least16_t;
typedef /* integer */ int_least32_t;
typedef /* integer */ int_least64_t;

typedef /* integer */ uint_least8_t;
typedef /* integer */ uint_least16_t;
typedef /* integer */ uint_least32_t;
typedef /* integer */ uint_least64_t;

typedef /* integer */ int_fast8_t;
typedef /* integer */ int_fast16_t;
typedef /* integer */ int_fast32_t;
typedef /* integer */ int_fast64_t;

typedef /* integer */ uint_fast8_t;
typedef /* integer */ uint_fast16_t;
typedef /* integer */ uint_fast32_t;
typedef /* integer */ uint_fast64_t;

typedef /* integer */ intmax_t;
typedef /* integer */ uintmax_t;

typedef /* integer */ intptr_t;
typedef /* integer */ uintptr_t;
```

## Macros

```C
int8_t  INT8_C (x);
uint8_t UINT8_C (x);

int16_t  INT16_C (x);
uint16_t UINT16_C (x);

int32_t  INT32_C (x);
uint64_t UINT32_C (x);

int64_t  INT64_C (x);
uint64_t UINT64_C (x);

intmax_t  INTMAX_C (x);
uintmax_t UINTMAX_C (x);
```

## Macro Constants

```C
#define SIZE_MAX
// Annex-K
#define RSIZE_MAX

#define PTRDIFF_MIN
#define PTRDIFF_MAX

#define SIG_ATOMIC_MIN
#define SIG_ATOMIC_MAX

#define WINT_MIN
#define WINT_MAX

#define WCHAR_MIN
#define WCHAR_MAX

#define INT8_MIN
#define INT8_MAX
#define UINT8_MAX

#define INT16_MIN
#define INT16_MAX
#define UINT16_MAX

#define INT32_MIN
#define INT32_MAX
#define UINT32_MAX

#define INT64_MIN
#define INT64_MAX
#define UINT64_MAX

#define INTMAX_MIN
#define INTMAX_MAX
#define UINTMAX_MAX

#define INTPTR_MIN
#define INTPTR_MAX
#define UINTPTR_MAX

#define INT_LEAST8_MIN
#define INT_LEAST8_MAX
#define UINT_LEAST8_MAX

#define INT_LEAST16_MIN
#define INT_LEAST16_MAX
#define UINT_LEAST16_MAX

#define INT_LEAST32_MIN
#define INT_LEAST32_MAX
#define UINT_LEAST32_MAX

#define INT_LEAST64_MIN
#define INT_LEAST64_MAX
#define UINT_LEAST64_MAX

#define INT_FAST8_MIN
#define INT_FAST8_MAX
#define UINT_FAST8_MAX

#define INT_FAST16_MIN
#define INT_FAST16_MAX
#define UINT_FAST16_MAX

#define INT_FAST32_MIN
#define INT_FAST32_MAX
#define UINT_FAST32_MAX

#define INT_FAST64_MIN
#define INT_FAST64_MAX
#define UINT_FAST64_MAX
```
