### TAG files
TAG format is a very simple, custom format dedicated to annotate offsets in executable. Its basic form is the following:
```
<RVA>;<comment>
```
PE-sieve uses this format to annotate offsets in the PE file, where the hooks (or other type of patches) have been discovered.

If the PE-sieve detected any patches, the modified PE file will be dumped along with the accompanying TAG file:

![Dumped TAG file](https://raw.githubusercontent.com/wiki/hasherezade/pe-sieve/images/dump_with_tag.png)

Example of a main JSON report - noting about the number of patches, and a TAG file - describing more details:

![Report with patches](https://raw.githubusercontent.com/wiki/hasherezade/pe-sieve/images/json_and_tags.png)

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

You can see the list of all the tags by opening the dedicated panel:

![Tags panel in PE-bear](https://raw.githubusercontent.com/wiki/hasherezade/pe-sieve/images/tags_panel.png)

The tagged offsets will be marked with a "star" in the disassembler view:

![Hooks in PE-bear](https://raw.githubusercontent.com/wiki/hasherezade/pe-sieve/images/tags_in_pe-bear.png)

### Loading TAGs into IDA

The same TAG file can be also loaded into IDA, with the help of the [IFL plugin](https://github.com/hasherezade/ida_ifl).

First load the dumped executable, where the hooks/patches have been detected. Open IFL, then click "Load names" that is located at the bottom of the panel:

![IFL -> Load names](https://raw.githubusercontent.com/wiki/hasherezade/pe-sieve/images/load_tags_ida1.png)

Then, choose the TAG format from the menu:

![Choose TAG format](https://raw.githubusercontent.com/wiki/hasherezade/pe-sieve/images/load_tags_ida2.png)

And supply the appropriate TAG file. The comments describing patched places will be added into IDA database.