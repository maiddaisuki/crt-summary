# float.h | Floating-Point Instruction Sets

## Functions

```C
/**
 * Not available on x64 platforms.
 */
int _set_SSE2_enable (int flag);

/**
 * Available on x64 platform only.
 */
int _get_FMA3_enable (void);
int _set_FMA3_enable (int flag);
```

Microsoft Documentation:

- [\_get_FMA3_enable, \_set_FMA3_enable](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/get-fma3-enable-set-fma3-enable)
- [\_set_SSE2_enable](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/set-sse2-enable)
