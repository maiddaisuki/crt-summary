# conio.h | Port I/O

These functions are no longer available in CRT.

## Functions

```C
// inp
int _inp (
  unsigned short port
);

// outp
int _outp (
  unsigned short port,
  int            data
);

// inpw
unsigned short _inpw (
  unsigned short port
);

// outpw
unsigned short _outpw (
  unsigned short port,
  unsigned short data
);

unsigned long _inpd (
  unsigned short port
);

unsigned long _outpd (
  unsigned short port,
  unsigned long  data
);
```

Microsoft Documentation:

- [\_inp, \_inpw, \_inpd](https://learn.microsoft.com/en-us/cpp/c-runtime-library/inp-inpw-inpd)
- [\_outp, \_outpw, \_outpd](https://learn.microsoft.com/en-us/cpp/c-runtime-library/outp-outpw-outpd)
