# process.h | Process Creation

## Functions

```C
// execv
intptr_t _execv (
  const char *filename,
  const char **argv
);

// ecexve
intptr_t _execve (
  const char  *filename,
  const char **argv,
  const char **envp
);

// execvp
intptr_t _execvp (
  const char  *filename,
  const char **argv
);

// execl
intptr_t _execl (
  const char *filename,
  const char *arg0,
  ...,
  NULL
);

// execle
intptr_t _execle (
  const char *filename,
  const char *arg0,
  ...,
  NULL,
  const char **envp
);

// execlp
intptr_t _execlp (
  const char *filename,
  const char *arg0,
  ...,
  NULL
);
```

Microsoft Documentation:

- [\_execv](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/execv-wexecv)
- [\_execve](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/execve-wexecve)
- [\_execvp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/execvp-wexecvp)
- [\_execl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/execl-wexecl)
- [\_execle](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/execle-wexecle)
- [\_execlp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/execlp-wexeclp)
