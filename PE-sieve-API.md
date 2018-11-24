PE-sieve (DLL version) exposes a small [API](https://github.com/hasherezade/pe-sieve/blob/master/include/pe_sieve_api.h). <br/>
In order to use it in your projects you need to add to the includes the following headers: [pe-sieve/include](https://github.com/hasherezade/pe-sieve/tree/master/include). <br/>
Currently, 3 functions are exported:
```
void PESIEVE_API __stdcall PESieve_help(void);
DWORD PESIEVE_API __stdcall PESieve_version(void);
t_report PESIEVE_API __stdcall PESieve_scan(t_params args);
```
+ `PESieve_help` : information
  + Shows a MessageBox with the informations about PE-sieve.
+ `PESieve_version` : information
  + Returns a version number [in a `DWORD` form](https://github.com/hasherezade/pe-sieve/blob/master/pe_sieve.h#L11).
+ `PESieve_scan` : scan
  + Performs a PE-sieve scan with a supplied set of parameters (defined as a structure [`t_params`](https://github.com/hasherezade/pe-sieve/blob/master/include/pe_sieve_types.h)). Returns a summary of the scan in a variable of type [`t_report`](https://github.com/hasherezade/pe-sieve/blob/master/include/pe_sieve_types.h).
