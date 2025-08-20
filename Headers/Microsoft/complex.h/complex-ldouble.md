# complex.h | Complex Numbers

## Types

```C
typedef /**/ _Lcomplex;
```

## Functions

```C
_Lcomplex _LCbuild (long double real, long double imag);
longg double norml (_Lcomplex x);

_Lcomplex _LCmulcc (_Lcomplex x, _Lcomplex y);
_Lcomplex _LCmulcr (_Lcomplex x, long double y);

long double creall (_Lcomplex z);
long double cimagl (_Lcomplex z);

long double cargl (_Lcomplex z);
long double cabsl (_Lcomplex z);

_Lcomplex conjl (_Lcomplex z);
_Lcomplex cprojl (_Lcomplex z);

_Lcomplex cpowl (_Lcomplex base, _Lcomplex power);
_Lcomplex csqrtl (_Lcomplex z);

_Lcomplex cexpl (_Lcomplex z);
_Lcomplex clogl (_Lcomplex z);
_Lcomplex clog10 (_Lcomplex x);

_Lcomplex csinl (_Lcomplex z);
_Lcomplex ccosl (_Lcomplex z);
_Lcomplex ctanl (_Lcomplex z);

_Lcomplex casinl (_Lcomplex z);
_Lcomplex cacosl (_Lcomplex z);
_Lcomplex catanl (_Lcomplex z);

_Lcomplex csinhl (_Lcomplex z);
_Lcomplex ccoshl (_Lcomplex z);
_Lcomplex ctanhl (_Lcomplex z);

_Lcomplex casinhl (_Lcomplex z);
_Lcomplex cacoshl (_Lcomplex z);
_Lcomplex catanhl (_Lcomplex z);
```

Microsoft Documentation:

- [\_LCbuild](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cbuild-fcbuild-lcbuild)
- [norml](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/norm-normf-norml1)
- [\_LCmulcc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cmulcc-fcmulcc-lcmulcc)
- [\_LCmulcr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cmulcr-fcmulcr-lcmulcr)
- [creall](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/creal-crealf-creall)
- [cimagl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cimag-cimagf-cimagl)
- [cargl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/carg-cargf-cargl)
- [cabsl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cabs-cabsf-cabsl)
- [conjl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/conj-conjf-conjl)
- [cprojl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cproj-cprojf-cprojl)
- [cpowl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cpow-cpowf-cpowl)
- [csqrtl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/csqrt-csqrtf-csqrtl)
- [cexpl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cexp-cexpf-cexpl)
- [clogl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/clog-clogf-clogl)
- [clog10l](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/clog10-clog10f-clog10l)
- [ccosl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ccos-ccosf-ccosl)
- [csinl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/csin-csinf-csinl)
- [ctanl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ctan-ctanf-ctanl)
- [cacosl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cacos-cacosf-cacosl)
- [casinl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/casin-casinf-casinl)
- [catanl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/catan-catanf-catanl)
- [ccoshl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ccosh-ccoshf-ccoshl)
- [csinhl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/csinh-csinhf-csinhl)
- [ctanhl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ctanh-ctanhf-ctanhl)
- [cacoshl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cacosh-cacoshf-cacoshl)
- [casinhl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/casinh-casinhf-casinhl)
- [catanhl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/catanh-catanhf-catanhl)
