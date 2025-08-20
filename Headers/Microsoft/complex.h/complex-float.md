# complex.h | Complex Numbers

## Types

```C
typedef /**/ _Fcomplex;
```

## Functions

```C
_Fcomplex _FCbuild (float real, float imag);
float normf (_Fcomplex x);

_Fcomplex _FCmulcc (_Fcomplex x, _Fcomplex y);
_Fcomplex _FCmulcr (_Fcomplex x, float y);

float crealf (_Fcomplex z);
float cimagf (_Fcomplex z);

float cargf (_Fcomplex z);
float cabsf (_Fcomplex z);

_Fcomplex conjf (_Fcomplex z);
_Fcomplex cprojf (_Fcomplex z);

_Fcomplex cpowf (_Fcomplex base, _Fcomplex power);
_Fcomplex csqrtf (_Fcomplex z);

_Fcomplex cexpf (_Fcomplex z);
_Fcomplex clogf (_Fcomplex z);
_Fcomplex clog10 (_Fcomplex x);

_Fcomplex csinf (_Fcomplex z);
_Fcomplex ccosf (_Fcomplex z);
_Fcomplex ctanf (_Fcomplex z);

_Fcomplex casinf (_Fcomplex z);
_Fcomplex cacosf (_Fcomplex z);
_Fcomplex catanf (_Fcomplex z);

_Fcomplex csinhf (_Fcomplex z);
_Fcomplex ccoshf (_Fcomplex z);
_Fcomplex ctanhf (_Fcomplex z);

_Fcomplex casinhf (_Fcomplex z);
_Fcomplex cacoshf (_Fcomplex z);
_Fcomplex catanhf (_Fcomplex z);
```

Microsoft Documentation:

- [\_FCbuild](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cbuild-fcbuild-lcbuild)
- [normf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/norm-normf-norml1)
- [\_FCmulcc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cmulcc-fcmulcc-lcmulcc)
- [\_FCmulcr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cmulcr-fcmulcr-lcmulcr)
- [crealf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/creal-crealf-creall)
- [cimagf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cimag-cimagf-cimagl)
- [cargf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/carg-cargf-cargl)
- [cabsf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cabs-cabsf-cabsl)
- [conjf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/conj-conjf-conjl)
- [cprojf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cproj-cprojf-cprojl)
- [cpowf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cpow-cpowf-cpowl)
- [csqrtf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/csqrt-csqrtf-csqrtl)
- [cexpf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cexp-cexpf-cexpl)
- [clogf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/clog-clogf-clogl)
- [clog10f](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/clog10-clog10f-clog10l)
- [ccosf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ccos-ccosf-ccosl)
- [csinf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/csin-csinf-csinl)
- [ctanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ctan-ctanf-ctanl)
- [cacosf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cacos-cacosf-cacosl)
- [casinf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/casin-casinf-casinl)
- [catanf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/catan-catanf-catanl)
- [ccoshf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ccosh-ccoshf-ccoshl)
- [csinhf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/csinh-csinhf-csinhl)
- [ctanhf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ctanh-ctanhf-ctanhl)
- [cacoshf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cacosh-cacoshf-cacoshl)
- [casinhf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/casinh-casinhf-casinhl)
- [catanhf](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/catanh-catanhf-catanhl)
