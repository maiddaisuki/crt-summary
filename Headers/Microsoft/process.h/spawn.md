# process.h | Process Creation

## Fucntions

```C
// spawnv
intptr_t _spawnv (
  int         mode,
  const char *filename,
  const char **argv
);

// spawnve
intptr_t _spawnve (
  int          mode,
  const char  *filename,
  const char **argv,
  const char **envp
);

// spawnvp
intptr_t _spawnvp (
  int          mode,
  const char  *filename,
  const char **argv
);

// spawnvpe
intptr_t _spawnvpe (
  int         mode,
  const char *filename,
  const char **argv,
  const char **envp
);

// spawnl
intptr_t _spawnl (
  int         mode,
  const char *filename,
  const char *arg0,
  ...,
  NULL
);

// spawnle
intptr_t _spawnle (
  int         mode,
  const char *filename,
  const char *arg0,
  ...,
  NULL,
  const char **envp
);

// spawnlp
intptr_t _spawnlp (
  int         mode,
  const char *filename,
  const char *arg0,
  ...,
  NULL
);

// spawnlpe
intptr_t _spawnlpe (
  int mode,
  const char *filename,
  const char *arg0,
  ...,
  NULL,
  const char **envp
);

// cwait
intptr_t _cwait (
  int *status,
  intptr_t handle,
  int action
);
```

Microsoft Documentation:

- [\_spawnv](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/spawnv-wspawnv)
- [\_spawnve](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/spawnve-wspawnve)
- [\_spawnvp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/spawnvp-wspawnvp)
- [\_spawnvpe](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/spawnvpe-wspawnvpe)
- [\_spawnl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/spawnl-wspawnl)
- [\_spawnle](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/spawnle-wspawnle)
- [\_spawnlp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/spawnlp-wspawnlp)
- [\_spawnlpe](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/spawnlpe-wspawnlpe)
- [\_cwait](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/cwait)

## Macro Constants

```C
// `mode` argument to `_spawn` functions
#define _P_WAIT
#define _P_NOWAIT
#define _P_NOWAITO
#define _P_OVERLAY
#define _P_DETACH

// `action` argument to `_cwait`
#define _WAIT_CHILD
#define _WAIT_GRANDCHILD
```

Microsoft Documentation:

- [\_P\_\*](https://learn.microsoft.com/en-us/cpp/c-runtime-library/spawn-constants) constants.
- [\_WAIT\_\*](https://learn.microsoft.com/en-us/cpp/c-runtime-library/wait-child-wait-grandchild) constants.
