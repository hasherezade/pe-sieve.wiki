# FAQ

### What is PE-sieve?
<b>PE-sieve</b> is a light-weight tool that helps to detect malware running on the system, as well as to collect the potentially malicious material for further analysis.<br/>
Recognizes and dumps variety of implants within the scanned process, such as:
+ replaced/injected PEs
+ shellcodes
+ hooks, and other in-memory patches.

Detects inline hooks, Process Hollowing, [Process Doppelgänging](https://hshrzd.wordpress.com/2017/12/18/process-doppelganging-a-new-way-to-impersonate-a-process/), [Reflective DLL Injection](https://github.com/stephenfewer/ReflectiveDLLInjection), etc.

It can be used for dynamic malware unpacking (see examples [here](https://www.youtube.com/watch?v=rH4XzNwgVoo&list=PL3CZ2aaB7m81RkmXVIMakHGh6-MEwhe4i)).

PE-sieve works on Windows, the lowest supported version is XP.
<hr/>

### For whom is this tool dedicated?

This tool is intended to help malware analysts, malware hunters, and incident responders in their daily work.

Having a new sample to be analyzed, we can unpack it with PE-sieve very fast, extracting the payload that can be then easily identified and used for further analysis.

When we want to collect material from an infected system of a client, [HollowsHunter](https://github.com/hasherezade/hollows_hunter) (an extended PE-sieve based scanner) can scan the full system, dumping the injected code from each and every accessible process.

It can also help in cases when the infected client doesn't know what is the sample that started the infection. PE-sieve/HollowsHunter will search for injected material in running processes, and then dump the malicious PE.
<hr/>

### Is PE-sieve an anti-malware solution?

Not really. PE-sieve hints about suspicious indicators, however it does not give a final judgment if the process was in fact malicious. For example, it detects hooks - but it cannot judge if the hook was done for malicious or for legitimate purpose. So, its role is rather to supply a raw material for further processing/analysis, and to hint what are the processes you should examine closer.

<hr/>

### PE-sieve gives me a lot of false positives! Why?

I need to emphasize it again: PE-sieve is a tool to detect code implants, not to make a judgment about them. It will detect all sort of hooks, hot-patching, and modifications in a process. There are multiple reasons why such modifications can be installed, and they may not necessarily be malicious. PE-sieve may be especially noisy in presence of some antivirus software - just because they do monitor applications by hooking them. I am planning to implement whitelists in the future, that would help to reduce the noise. 

<hr/>

### How to get it?

You can download <b>the latest stable version</b> from [releases](https://github.com/hasherezade/pe-sieve/releases).<br/>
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

![Scanning a process](https://raw.githubusercontent.com/wiki/hasherezade/pe-sieve/images/pe-sieve_scan_diagram.png)

If the process was indeed infected, malware has injected its implants inside. PE-sieve will detect them and dump into a dedicated folder, along with a JSON report describing details of the detected material. 
The implanted PE files will be automatically unmapped, reconstructed, and ready to be analyzed by other tools. If any of the modules within the process was hooked or patched, PE-sieve will generate [a TAG file, helpful in investigating the changes](https://github.com/hasherezade/pe-sieve/wiki/Investigating-hooks-and-patches).

PE-sieve comes with a simple command-line interface. The parameters allows to extend the functionality beyond the default scan. To see the full list of commands, you can deploy it without any parameters.

![PE-sieve commands](https://raw.githubusercontent.com/wiki/hasherezade/pe-sieve/images/pe-sieve_mainscreen.png)

<hr/>

### PE-sieve vs HollowsHunter - what is the difference?

PE-sieve is meant to be a light-weight engine dedicated to scan a single process. It can be [built as an EXE or as a DLL](https://github.com/hasherezade/pe-sieve/wiki/How-to-build). The DLL version [exposes a simple API](https://github.com/hasherezade/pe-sieve/wiki/PE-sieve-API) and can be easily integrated with other applications.<br/>
If instead of scanning a particular process you want to <b>scan your full system with PE-sieve</b>, you can use [HollowsHunter](https://github.com/hasherezade/hollows_hunter). It contains PE-sieve (a DLL version), but offers also some other features and filters on the top of this base.
Hollows Hunter is a command-line application with an interface similar to PE-sieve:

![HollowsHunter interface](https://raw.githubusercontent.com/wiki/hasherezade/pe-sieve/images/hollows_hunter_mainscreen.png)
<hr/>

