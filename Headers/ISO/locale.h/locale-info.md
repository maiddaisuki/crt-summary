# locale.h | Locale Information

CRT's `struct lconv` is missing the following fields added in C99:

- `int_p_cs_precedes`
- `int_n_cs_precedes`
- `int_p_sep_by_space`
- `int_n_sep_by_space`
- `int_p_sign_posn`
- `int_n_sign_posn`

## Types

```C
struct lconv {
  /**
   * Numeric Formatting
   */
  char *decimal_point;
  char *thousands_sep;
  char *grouping;

  // Microsoft
  wchar_t *_wdecimal_point;
  wchar_t *_wthousands_sep;

  /**
   * Monetary Numeric Formatting
   */
  char *mon_decimal_point;
  char *mon_thousands_sep;
  char *mon_grouping;

  char *positive_sign;
  char *negative_sign;

  char *currency_symbol;
  char  frac_digits;

  char p_cs_precedes;
  char n_cs_precedes;

  char p_sep_by_space;
  char n_sep_by_space;

  char p_sign_posn;
  char n_sign_posn;

  // Microsoft
  wchar_t *_wmon_decimal_point;
  wchar_t *_wmon_thousands_sep;
  wchar_t *_wpositive_sign;
  wchar_t *_wnegative_sign;
  wchar_t *_wcurrency_symbol;

  /**
   * International Monetary Numeric Formatting
   */
  char *int_curr_symbol;
  char  int_frac_digits;

  // Microsoft
  wchar_t *_wint_curr_symbol;
}
```

## Functions

```C
struct lconv *localeconv (void);
```

Microsoft Documentation:

- [localeconv](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/localeconv)
