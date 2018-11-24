PE-sieve (DLL version) exposes a small [API](https://github.com/hasherezade/pe-sieve/blob/master/include/pe_sieve_api.h). <br/>
In order to use it in your projects you need to include the following headers:
+ [pe-sieve/include](https://github.com/hasherezade/pe-sieve/tree/master/include)

<hr/>

Currently, 3 functions are exported:

![PE-sieve DLL exports](https://raw.githubusercontent.com/wiki/hasherezade/pe-sieve/images/dll_exports.png)

Their definitions are in the header [`pe-sieve/include/pe_sieve_api.h`](https://github.com/hasherezade/pe-sieve/blob/master/include/pe_sieve_api.h):
```cpp
void PESIEVE_API __stdcall PESieve_help(void);
DWORD PESIEVE_API __stdcall PESieve_version(void);
t_report PESIEVE_API __stdcall PESieve_scan(t_params args);
```

<hr/>

### `PESieve_help` 
header:
```cpp
void PESIEVE_API __stdcall PESieve_help(void);
```
role: information
  + Shows a MessageBox with the informations about PE-sieve.
<hr/>

### `PESieve_version`
header:
```cpp
DWORD PESIEVE_API __stdcall PESieve_version(void);
```
role : information
  + Returns a version number [in a `DWORD` form](https://github.com/hasherezade/pe-sieve/blob/master/pe_sieve.h#L11).
<hr/>

### `PESieve_scan`
header:
```cpp
t_report PESIEVE_API __stdcall PESieve_scan(t_params args);
```
role : scan
  + Performs a PE-sieve scan with a supplied set of parameters (defined as a structure [`t_params`](https://github.com/hasherezade/pe-sieve/blob/master/include/pe_sieve_types.h)). Returns a summary of the scan in a variable of type [`t_report`](https://github.com/hasherezade/pe-sieve/blob/master/include/pe_sieve_types.h).
<hr/>
