# process.h | Process Creation

## Functions

```C
// execvpe
intptr_t _execvpe (
  const char  *filename,
  const char **argv,
  const char **envp
);

// execlpe
intptr_t _execlpe (
  const char *filename,
  const char *arg0,
  ...,
  NULL,
  const char **envp
);
```

Microsoft Documentation:

- [\_execvpe](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/execlpe-wexeclpe)
- [\_execlpe](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/execvpe-wexecvpe)
