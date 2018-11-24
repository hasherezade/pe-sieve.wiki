### TAG files
TAG format is a very simple, custom format dedicated to annotate offsets in executable. Its basic form is the following:
```
<RVA>;<comment>
```
PE-sieve uses this format to annotate offsets in the PE file, where the hooks (or other type of patches) have been detected.

If the PE-sieve discovered any patches, the modified PE file will be dumped, but also a TAG file will be generated in addition to the main JSON report:

![Dumped TAG file](https://hshrzd.files.wordpress.com/2018/09/tag_file.png)

Example of a report, along with a TAG file describing the detected hooks:

![Report with patches](https://hshrzd.files.wordpress.com/2018/09/report_with_patches.png)

Content of the TAG file:
```
ec7c;CreateWindowExW->402551;5
1e981;CharUpperW->4017be;5
```
Format:
```
<RVA>;<hooked_function>-><VA where the hook leads to>;<size of the patch>
```
For example – in the application presented above, two functions within User32.dll have been hooked: `CreateWindowExW` and `CharUpperW`. Their execution was redirected appropriately to offsets `0x402551` and `0x4017be`. We can find that those offsets are located in the main module, that was loaded at base `0x400000`.

Since the file that was patched is also dumped on the disk, we can load it into a disassembler and visit the annotated offsets, to see the hooks/patches in their original context. 

### Loading TAGs into PE-bear

The TAG file can be loaded i.e. into [PE-bear](https://github.com/hasherezade/pe-bear-releases/releases). Thanks to this, we can easily browse the found hooks and check the code that was overwritten.

TAG format is natively supported by PE-bear. Once you load the dumped executable into PE-bear, appropriate tag file will be automatically loaded (the only condition is, the TAG file must be located in the same directory as the PE).

![Hooks in PE-bear](https://hshrzd.files.wordpress.com/2018/09/pe_bear_loaded.png)

### Loading TAGs into IDA

The same TAG file can be also loaded into IDA, with the help of the [IFL plugin](https://github.com/hasherezade/ida_ifl).

First load the dumped executable, where the hooks/patches have been detected. Open IFL, then click "Load names" that is located at the bottom of the panel:

![Load Tags](https://hshrzd.files.wordpress.com/2018/07/load_names.png)

Then, choose the TAG format from the menu:

![Choose TAG format](https://hshrzd.files.wordpress.com/2018/07/tag.png)

And supply the appropriate TAG file. The comments describing patched places will be added into IDA database.