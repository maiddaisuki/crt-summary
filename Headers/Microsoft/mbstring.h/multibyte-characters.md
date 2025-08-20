# mbstring.h | Multibyte Characters

## Functions

```C
size_t _mbclen (const unsigned char* c);

unsigned int _mbbtombc (unsigned int c);
unsigned int _mbctombb (unsigned int c);

/**
 * Functions specific to code page 932
 */

unsigned int _mbctohira (unsigned int c);
unsigned int _mbctokata (unsigned int c);

unsigned int _mbcjistojms (unsigned int c);
unsigned int _mbcjmstojis (unsigned int c);
```

Microsoft Documentation:

- [\_mbclen](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbclen-mblen-mblen-l?)
- [\_mbbtombc, \_mbctombb](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbbtombc-mbbtombc-l)
- [\_mbctohira, \_mbctokata](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbctohira-mbctohira-l-mbctokata-mbctokata-l)
- [\_mbcjistojms, \_mbcjmstojis](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/mbcjistojms-mbcjistojms-l-mbcjmstojis-mbcjmstojis-l)
