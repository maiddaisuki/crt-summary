# stdlib.h | Bits

## Functions

```C
// Rotation

unsigned int _rotl (
  unsigned int value,
  unsigned int shift
);

unsigned int _rotr (
  unsigned int value,
  unsigned int shift
);

unsigned long _lrotl (
  unsigned long value,
  unsigned int  shift
);

unsigned long _lrotr (
  unsigned long value,
  unsigned int  shift
);

unsigned long _rotl64 (
  unsigned __int64 value,
  unsigned int     shift
);

unsigned __int64 _rotr64 (
  unsigned __int64 value,
  unsigned int     shift
);

// Byte Order

unsigned short _byteswap_ushort (
  unsigned short val
);

unsigned long _byteswap_ulong (
  unsigned long val
);

unsigned __int64 _byteswap_uint64 (
  unsigned __int64 val
);
```

Microsoft Documentation:

- [\_rotl, \_rotl64, \_rotr, \_rotr64](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/rotl-rotl64-rotr-rotr64)
- [\_lrotl, \_lrotr](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/lrotl-lrotr)
- [\_byteswap_ushort, \_byteswap_ulong, \_byteswap_uint64](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/byteswap-uint64-byteswap-ulong-byteswap-ushort)
