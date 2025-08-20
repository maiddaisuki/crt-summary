# complex.h | Complex Numbers

## Types

```C
typedef /**/ _Dcomplex;
```

## Functions

```C
_Dcomplex _Cbuild (double real, double imag);
double norm (_Dcomplex x);

_Dcomplex _Cmulcc (_Dcomplex x, _Dcomplex y);
_Dcomplex _Cmulcr (_Dcomplex x, double y);

double creal (_Dcomplex z);
double cimag (_Dcomplex z);

double carg (_Dcomplex z);
double cabs (_Dcomplex z);

_Dcomplex conj (_Dcomplex z);
_Dcomplex cproj (_Dcomplex z);

_Dcomplex cpow (_Dcomplex base, _Dcomplex power);
_Dcomplex csqrt (_Dcomplex z);

_Dcomplex cexp (_Dcomplex z);
_Dcomplex clog (_Dcomplex z);
_Dcomplex clog10 (_Dcomplex x);

_Dcomplex ccos (_Dcomplex z);
_Dcomplex csin (_Dcomplex z);
_Dcomplex ctan (_Dcomplex z);

_Dcomplex cacos (_Dcomplex z);
_Dcomplex casin (_Dcomplex z);
_Dcomplex catan (_Dcomplex z);

_Dcomplex ccosh (_Dcomplex z);
_Dcomplex csinh (_Dcomplex z);
_Dcomplex ctanh (_Dcomplex z);

_Dcomplex cacosh (_Dcomplex z);
_Dcomplex casinh (_Dcomplex z);
_Dcomplex catanh (_Dcomplex z);
```

Microsoft Documentation:

- [\_Cbuild](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cbuild-fcbuild-lcbuild)
- [norm](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/norm-normf-norml1)
- [\_Cmulcc](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cmulcc-fcmulcc-lcmulcc)
- [\_Cmulcr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cmulcr-fcmulcr-lcmulcr)
- [creal](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/creal-crealf-creall)
- [cimag](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cimag-cimagf-cimagl)
- [carg](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/carg-cargf-cargl)
- [cabs](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cabs-cabsf-cabsl)
- [conj](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/conj-conjf-conjl)
- [cproj](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cproj-cprojf-cprojl)
- [cpow](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cpow-cpowf-cpowl)
- [csqrt](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/csqrt-csqrtf-csqrtl)
- [cexp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cexp-cexpf-cexpl)
- [clog](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/clog-clogf-clogl)
- [clog10](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/clog10-clog10f-clog10l)
- [ccos](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ccos-ccosf-ccosl)
- [csin](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/csin-csinf-csinl)
- [ctan](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ctan-ctanf-ctanl)
- [cacos](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cacos-cacosf-cacosl)
- [casin](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/casin-casinf-casinl)
- [catan](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/catan-catanf-catanl)
- [ccosh](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ccosh-ccoshf-ccoshl)
- [csinh](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/csinh-csinhf-csinhl)
- [ctanh](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/ctanh-ctanhf-ctanhl)
- [cacosh](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cacosh-cacoshf-cacoshl)
- [casinh](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/casinh-casinhf-casinhl)
- [catanh](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/catanh-catanhf-catanhl)
