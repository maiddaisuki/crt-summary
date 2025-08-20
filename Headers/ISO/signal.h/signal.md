# signal.h

## Types

```C
typedef /* integer */ sig_atomic_t;
```

## Functions

```C
void *signal (
  int sig,
  int (* func) (int, int)
);

int raise (
  int sig
);
```

Microsoft Documentation:

- [signal](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/signal)
- [raise](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/raise)

## Macro Constants

```C
// `func` argument to `signal`
#define SIG_DFL
#define SIG_IGN
// Microsoft
#define SIG_GET
#define SIG_SGE
#define SIG_ACK

// return value of `signal` on error
#define SIG_ERR

// Signals
#define SIGABRT
#define SIGFPE
#define SIGILL
#define SIGINT
#define SIGSEGV
#define SIGTERM
// Microsoft
#define SIGABRT_COMAPT
```

Microsoft Documentation:

- [SIG\_\*](https://learn.microsoft.com/en-us/cpp/c-runtime-library/signal-action-constants) constants
