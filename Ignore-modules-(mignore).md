You can define a list of modules that will be excluded from the scan:
```
/mignore <list_of_modules>
```

For example:
```
/mignore clr.dll;ntdll.dll
```

Example:
-
Fiddler.exe is detected as suspicious because of the `clr.dll` that is patched. It is a false positive, and we want to exclude it from the scan. After using the `/mignore clr.dll`, the process is marked as clean.

![mignore example](https://raw.githubusercontent.com/wiki/hasherezade/pe-sieve/images/ignore_module.png)