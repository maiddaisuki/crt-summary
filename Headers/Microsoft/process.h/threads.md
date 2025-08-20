# process.h | Threads

## Functions

```C
uintptr_t _beginthread (
  void (__cdecl *start) (void *),
  unsigned stack_size,
  void    *param
);

void _endthread (void);

uintptr_t _beginthreadex (
  void     *security,
  unsigned  stack_size,
  unsigned (__stdcall *start) (void *),
  void     *param,
  unsigned  start_state,
  unsigned *thread_id
);

void _endthreadex (
  int exit_code
);
```

Microsoft Documentation:

- [\_beginthread, \_beginthreadex](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/beginthread-beginthreadex)
- [\_endthread, \_endthreadex](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/endthread-endthreadex)
