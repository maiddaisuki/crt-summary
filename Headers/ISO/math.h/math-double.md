# math.h | double functions

## Functions

```C
double frexp (double value, int *exponent);
double ldexp (double value, int exponent);
double fabs (double number);
double fmod (double numerator, double denominator);
double modf (double value, double *integer);

double ceil (double x);
double floor (double x);

double pow (double base, double power);
double sqrt (double x);

double exp (double x);

double log (double x);
double log10 (double x);

double sin (double x);
double cos (double x);
double tan (double x);

double asin (double x);
double acos (double x);
double atan (double x);

double atan2 (double x, double y);

double sinh (double x);
double cosh (double x);
double tanh (double x);

/**
 * C99
 */

double nan (const char *string);

double copysign (double x, double y);

double scalbn (double x, int n);
double scalbln (double x, long int n);

double fmin (double x, double y);
double fmax (double x, double y);

double fdim (double x, double y);

double fma (double x, double y, double z);

double remainder (double numerator, double denominator);
double remquo (double x, double y, int *quo);

double trunc (double x);

double round (double x);
long int lround (double x);
long long int llround (double x);

double rint (double x);
long int lrint (double x);
long long int llrint (double x);

double nextafter (double x, double y);
double nexttoward (double x, long double y);

double nearbyint (double x);

double cbrt ( double x);
double hypot (double x, double y);

double expm1 (double x);
double exp2 (double x);

double log1p (double x);
double log2 (double x);
double logb (double x);
int ilogb (double x);

double asinh (double x);
double acosh (double x);
double atanh (double x);

double erf (double x);
double erfc (double x);

double lgamma (double x);
double tgamma (double x);
```

Microsoft Documentation:

- [nan](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/nan-nanf-nanl)
- [frexp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/frexp)
- [ldexp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ldexp)
- [scalbn, scalbln](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/scalbn-scalbnf-scalbnl-scalbln-scalblnf-scalblnl)
- [copysign](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/copysign-copysignf-copysignl-copysign-copysignf-copysignl)
- [fabs](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fabs-fabsf-fabsl)
- [fmod](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fmod-fmodf)
- [modf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/modf-modff-modfl)
- [fmin](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fmin-fminf-fminl)
- [fmax](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fmax-fmaxf-fmaxl)
- [fdim](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fdim-fdimf-fdiml)
- [fma](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fma-fmaf-fmal)
- [remainder](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/remainder-remainderf-remainderl)
- [remquo](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/remquo-remquof-remquol)
- [ceil](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ceil-ceilf-ceill)
- [floor](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/floor-floorf-floorl)
- [trunc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/trunc-truncf-truncl)
- [round](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/round-roundf-roundl)
- [lround, llround](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/lround-lroundf-lroundl-llround-llroundf-llroundl)
- [rint](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/rint-rintf-rintl)
- [lrint, llrint](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/lrint-lrintf-lrintl-llrint-llrintf-llrintl)
- [nextafter, nexttoward](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/nextafter-functions)
- [nearbyint](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/nearbyint-nearbyintf-nearbyintl1)
- [pow](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/pow-powf-powl)
- [sqrt](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sqrt-sqrtf-sqrtl)
- [cbrt](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cbrt-cbrtf-cbrtl)
- [hypot](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cbrt-cbrtf-cbrtl)
- [exp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/exp-expf)
- [expm1](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/expm1-expm1f-expm1l)
- [exp2](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/exp2-exp2f-exp2l)
- [log, log10](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/log-logf-log10-log10f)
- [log1p](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/log1p-log1pf-log1pl2)
- [log2](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/log2-log2f-log2l)
- [logb](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/logb-logbf-logbl-logb-logbf)
- [ilogb](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ilogb-ilogbf-ilogbl2)
- [cos](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cos-cosf-cosl)
- [sin](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sin-sinf-sinl)
- [tan](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tan-tanf-tanl)
- [asin](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/asin-asinf-asinl)
- [acos](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/acos-acosf-acosl)
- [atan, atan2](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/atan-atanf-atanl-atan2-atan2f-atan2l)
- [cosh](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cosh-coshf-coshl)
- [sinh](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/sinh-sinhf-sinhl)
- [tanh](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tanh-tanhf-tanhl)
- [acosh](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/acosh-acoshf-acoshl)
- [asinh](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/asinh-asinhf-asinhl)
- [atanh](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/atanh-atanhf-atanhl)
- [erf, erfc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/erf-erff-erfl-erfc-erfcf-erfcl)
- [lgamma](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/lgamma-lgammaf-lgammal)
- [tgamma](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/tgamma-tgammaf-tgammal)

## Feature Macros

```C
// may be defined by the implementation
#define FP_FAST_FMA
```
