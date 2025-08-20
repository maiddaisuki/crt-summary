# process.h | Process Creation

## Functions

```C
intptr_t _wexecv (const wchar_t *filename, const wchar_t **argv);
intptr_t _wexecve (const wchar_t *filename, const wchar_t **argv, const wchar_t **envp);
intptr_t _wexecvp (const wchar_t *filename, const wchar_t **argv);
intptr_t _wexecvpe (const wchar_t *filename, const wchar_t **argv, const wchar_t **envp);

intptr_t _wexecl (const wchar_t *filename, const wchar_t *arg0, ..., NULL);
intptr_t _wexecle (const wchar_t *filename, const wchar_t *arg0, ..., NULL, const wchar_t **envp);
intptr_t _wexeclp (const wchar_t *filename, const wchar_t *arg0, ..., NULL);
intptr_t _wexeclpe (const wchar_t *filename, const wchar_t *arg0, ..., NULL, const wchar_t **envp);
```

Microsoft Documentation:

- [\_wexecv](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/execv-wexecv)
- [\_wexecve](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/execve-wexecve)
- [\_wexecvp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/execvp-wexecvp)
- [\_wexecvpe](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/execlpe-wexeclpe)
- [\_wexecl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/execl-wexecl)
- [\_wexecle](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/execle-wexecle)
- [\_wexeclp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/execlp-wexeclp)
- [\_wexeclpe](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/execvpe-wexecvpe)
