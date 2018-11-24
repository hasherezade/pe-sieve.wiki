### What is PE-sieve?
<b>PE-sieve</b> is a light-weight tool that helps to detect malware running on the system, as well as to collect the potentially malicious material for further analysis.<br/>
Recognizes and dumps variety of implants within the scanned process, such as:
+ replaced/injected PEs
+ shellcodes
+ hooks, and other in-memory patches.
Detects inline hooks, Process Hollowing, Process Doppelgänging, Reflective DLL Injection, etc.

It can be used for dynamic malware unpacking (see examples [here](https://www.youtube.com/watch?v=rH4XzNwgVoo&list=PL3CZ2aaB7m81RkmXVIMakHGh6-MEwhe4i)).
<hr/>

### How to get it?

You can download the latest stable release from [releases](https://github.com/hasherezade/pe-sieve/releases).<br/>
Fresh test builds (ahead of the official release) can be found here:
+ [32-bit](https://goo.gl/PnM3U2)
+ [64-bit](https://goo.gl/scP1Hi)

If you want to build it by yourself from the sources, follow this [small guide](https://github.com/hasherezade/pe-sieve/wiki/How-to-build).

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
The implanted PE files will be automatically unmapped, reconstructed, and ready to be analyzed by other tools. If any of the modules within the process was hooked or patched, PE-sieve will generate [a TAG file, helpful in investigating the changes](https://github.com/hasherezade/pe-sieve/wiki/Investigating-hooks-and-patches).

PE-sieve comes with a simple command-line interface. The parameters allows to extend the functionality beyond the default scan. To see the full list of commands, you can deploy it without any parameters.

![PE-sieve commands](https://user-images.githubusercontent.com/3115348/47978022-9cdc7580-e0bb-11e8-8657-6c7bd6e52ec9.png)

<hr/>

### PE-sieve vs HollowsHunter - what is the difference?

PE-sieve is meant to be a light-weight engine dedicated to scan a single process. It can be [built as an EXE or as a DLL](https://github.com/hasherezade/pe-sieve/wiki/How-to-build). The DLL version [exposes a simple API](https://github.com/hasherezade/pe-sieve/wiki/PE-sieve-API) and can be easily integrated with other applications.<br/>
If instead of scanning a particular process you want to <b>scan your full system with PE-sieve</b>, you can use [HollowsHunter](https://github.com/hasherezade/hollows_hunter). It contains PE-sieve (a DLL version), but offers also some other features and filters on the top of this base.
Hollows Hunter is a command-line application with an interface similar to PE-sieve:

![HollowsHunter interface](https://user-images.githubusercontent.com/3115348/47977923-3c4d3880-e0bb-11e8-85a4-5af5756959e1.png)
<hr/>

### Other projects using PE-sieve/HollowsHunter
+ [LOKI](https://github.com/Neo23x0/Loki) - using PE-sieve
+ [tknk_scanner](https://github.com/pinksawtooth/tknk_scanner) - using HollowsHunter
<hr/>
