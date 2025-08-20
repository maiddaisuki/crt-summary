# Library Files

See Microsoft Documentation for more details:

- <https://learn.microsoft.com/en-us/cpp/c-runtime-library/crt-library-features>

| Option | Macros                  | CRT          | Visual C++ Runtime | Startup Files | C++ Library  |
| ------ | ----------------------- | ------------ | ------------------ | ------------- | ------------ |
| /MT    | `_MT`                   | libucrt.lib  | libvcruntime.lib   | libcmt.lib    | libcpmt.lib  |
| /MTd   | `_MT`, `_DEBUG`         | libucrtd.lib | libvcruntimed.lib  | libcmtd.lib   | libcpmtd.lib |
| /MD    | `_MT`, `_DLL`           | ucrt.lib     | vcruntime.lib      | msvcrt.lib    | msvcprt.lib  |
| /MDd   | `_MT`, `_DLL`, `_DEBUG` | ucrtd.lib    | vcruntimed.lib     | msvcrtd.lib   | msvcprtd.lib |

Startup files used for managed code:

| Option    | Release     | Debug        |
| --------- | ----------- | ------------ |
| /clr      | msvcmrt.lib | msvcmrtd.lib |
| /clr:pure | msvcurt.lib | msvcurtd.lib |

## Link Options

It is possible to change default behavior of some CRT functions by linking with
special object files.

See Microsoft Documentation for more details:

- <https://learn.microsoft.com/en-us/cpp/c-runtime-library/link-options>

| Native or CLR                   | Pure                 | Description                                                |
| ------------------------------- | -------------------- | ---------------------------------------------------------- |
| binmode.obj                     | pbinmode.obj         | Set `_fmode` to binary mode                                |
| chkstk.obj                      |                      | Enable stack-checking and `_alloca` support                |
| commode.obj                     | pcommode.obj         | Use "commit" flag by default with `fopen`                  |
| exe_initialize_mta.lib          |                      |                                                            |
| fp10.obj                        |                      | Changes the default precision control to 64 bits           |
| invalidcontinue.obj             | pinvalidcontinue.obj | Set default Invalid Parameter Handler to do nothing        |
| legacy_stdio_float_rounding.obj |                      |                                                            |
| loosefpmath.obj                 |                      | Ensures that floating point code tolerates denormal values |
| newmode.obj                     | pnewmode.obj         | Failed `malloc` call new handler on failure                |
| noarg.obj                       | pnoarg.obj           | Disable processing of `argc` and `argv`                    |
| nochkclr.obj                    |                      | Does nothing                                               |
| noenv.obj                       | pnoenv.obj           | Disable cached environment in CRT                          |
| nothrownew.obj                  | pnothrownew.obj      | Enable non-throwing `new`                                  |
| setargv.obj                     | psetargv.obj         | Enable command-line wildcard expansion                     |
| threadlocale.obj                | pthreadlocale.obj    | Enable per-thread locales by default                       |
| wsetargv.obj                    | pwsetargv.obj        | Enable command-line wildcard expansion                     |
