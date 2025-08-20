# fpieee.h | Floating-Point Exceptions

## Types

```C
_FPIEEE_VALUE {
  /* ??? */
}

_FPIEEE_RECORD {
  unsigned int RoundingMode;
  unsigned int Precision;
  unsigned int Operation;

  _FPIEEE_VALUE Operand1;
  _FPIEEE_VALUE Operand2;
  _FPIEEE_VALUE Result;

  /* ??? */ Cause;
  /* ??? */ Enable;
  /* ??? */ Status;
}
```

## Functions

```C
int _fpieee_flt (
  unsigned long               except,
  struct _EXCEPTION_POINTERS *execpt_info,
  int                       (* handler) (_FPIEEE_RECORD *)
);
```

Microsoft Documentation:

- [\_fpieee_flt](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/fpieee-flt)

## Macro Constants

```C
// `_FPIEEE_RECORD.Operation`
#define _FpCodeCompare
#define _FpCodeConvert
```
