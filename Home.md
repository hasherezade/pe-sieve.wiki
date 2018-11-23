### What is PE-sieve?
<b>PE-sieve</b> is a light-weight tool that helps to detect malware running on the system, as well as to collect the potentially malicious material for further analysis.<br/>
Recognizes and dumps variety of implants within the scanned process, such as:
+ replaced/injected PEs
+ shellcodes
+ hooks, and other in-memory patches.
Detects inline hooks, Process Hollowing, Process Doppelgänging, Reflective DLL Injection, etc.
<hr/>

### How it works?

[See the following slides for the detailed explanation](https://speakerdeck.com/hshrzd/pe-sieve-detecting-hooking-and-code-implants)

<hr/>

### How to use it?

In order to perform a basic scan, you just need to supply the PID of the target process:
```
pe-sieve.exe /pid <target_pid>
```
For example, if I suspect that the process `svchost.exe` is infected, and I want to scan it:

![Scanning a process](https://hshrzd.files.wordpress.com/2018/09/detected1.png)

If the process was indeed infected, malware has injected its implants inside. PE-sieve will detect them and dump into a dedicated folder, along with a JSON report describing details of the detected material. 
The implanted PE files will be automatically unmapped, reconstructed, and ready to be analyzed by other tools.

If, in case of scanning a particular process, you want to <b>scan your full system with PE-sieve</b>, you can use [HollowsHunter](https://github.com/hasherezade/hollows_hunter) - a PE-sieve wrapper with some extended features.

PE-sieve comes with a simple command-line interface. The parameters allows to extend the functionality beyond the default scan. To see the full list of commands, you can deploy PE-sieve without any parameters.

![PE-sieve commands](https://user-images.githubusercontent.com/3115348/47978022-9cdc7580-e0bb-11e8-8657-6c7bd6e52ec9.png)

<hr/>



