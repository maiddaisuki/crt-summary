# float.h | Floating-Point Environment

## Functions

```C
void _fpreset (void);

unsigned int _status87 (void);
unsigned int _statusfp (void);

/**
 * Only avaiable in x86 platforms.
 **/
void _statusfp2 (
  unsigned int *x86,
  unsigned int *sse2
);

void _set_controlfp (
  unsigned int new,
  unsigned int mask
);

unsigned int _control87 (
  unsigned int new,
  unsigned int mask
);

unsigned int _controlfp (
  unsigned int new,
  unsigned int mask
);

/**
 * Only avaiable in x86 platforms.
 **/
int __control87_2 (
  unsigned int  new,
  unsigned int  mask,
  unsigned int *x86_cw,
  unsigned int *sse2_cw
);

errno_t _controlfp_s (
  unsigned int *current,
  unsigned int  new,
  unsigned int  mask
);

unsigned int _clear87 (void);
unsigned int _clearfp (void);
```

Microsoft Documentation:

- [\_fpreset](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fpreset)
- [\_statusfp, \_status87, \_statusfp2](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/status87-statusfp-statusfp2)
- [\_set_controlfp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/set-controlfp)
- [\_control87, \_controlfp, \_\_control87_2](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/control87-controlfp-control87-2)
- [\_controlfp_s](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/controlfp-s)
- [\_clear87, \_clearfp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/clear87-clearfp)

## Macro Constants

```C
// `mask` argument
#define _MCW_DN
#define _MCW_EM
#define _MCW_IC
#define _MCW_RC
#define _MCW_PC

// Bits used with `_MCW_DN`
#define _DN_SAVE
#define _DN_FLUSH

// Bits used with `_MCW_EM`
#define _EM_INVALID
#define _EM_DENORMAL
#define _EM_ZERODIVIDE
#define _EM_OVERFLOW
#define _EM_UNDERFLOW
#define _EM_INEXACT
// output only
#define _EM_AMBIGUOUS

// Bits used with `_MCW_IC`
#define _AC_AFFINE
#define _AC_PROJECTIVE

// Bits used with `_MCW_RC`
#define _RC_CHOP
#define _RC_UP
#define _RC_DOWN
#define _RC_NEAR

// Bits used with `_MCW_PC`
#define _PC_24
#define _PC_53
#define _PC_64
```
