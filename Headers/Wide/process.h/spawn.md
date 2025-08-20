# process.h | Process Creation

## Functions

```C
intptr_t _wspawnv (int mode, const wchar_t *filename, const wchar_t **argv);
intptr_t _wspawnve (int mode, const wchar_t *filename, const wchar_t **argv, const wchar_t **envp);
intptr_t _wspawnvp (int mode, const wchar_t *filename, const wchar_t **argv);
intptr_t _wspawnvpe (int mode, const wchar_t *filename, const wchar_t **argv, const wchar_t **envp);

intptr_t _wspawnl (int mode, const wchar_t *filename, const wchar_t *arg0, ..., NULL);
intptr_t _wspawnle (int mode, const wchar_t *filename, const wchar_t *arg0, ..., NULL, const wchar_t **envp);
intptr_t _wspawnlp (int mode, const wchar_t *filename, const wchar_t *arg0, ..., NULL);
intptr_t _wspawnlpe (int mode, const wchar_t *filename, const wchar_t *arg0, ..., NULL, const wchar_t **envp);
```

Microsoft Documentation:

- [\_wspawnv](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/spawnv-wspawnv)
- [\_wspawnve](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/spawnve-wspawnve)
- [\_wspawnvp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/spawnvp-wspawnvp)
- [\_wspawnvpe](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/spawnvpe-wspawnvpe)
- [\_wspawnl](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/spawnl-wspawnl)
- [\_wspawnle](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/spawnle-wspawnle)
- [\_wspawnlp](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/spawnlp-wspawnlp)
- [\_wspawnlpe](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/spawnlpe-wspawnlpe)
