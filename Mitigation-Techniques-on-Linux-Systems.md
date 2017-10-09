Common mitigations techniques:
* ASLR
* NX
* Stack Canaries
* FORTIFY_SOURCE
* RELRO
* PIE

Except for ASLR, which effects system-wide configuration, all of the other techniques are user-space mitigation features that have to be enabled on a per-binary basis.

## Address Space Layout Randomization (ASLR)

Enables randomization of various memory allocation segments (stack, mmap, exec, brk, and vdso). When enabled, each invocation of a binary will have its memory allocations randomized within the available virtual address space on the system. As such, an exploit technique like [Ret2libc](https://en.wikipedia.org/wiki/Return-to-libc_attack), that requires static memory addresses of common library functions, is no longer effective.

The randomize_va_space kernel parameter defines system-wide configuration setting for ASLR. This parameter could be set to the following values:
* **0**: ASLR is turned OFF
* **1**: ASLR is turned ON (stack randomization)
* **2**: ASLR is turned ON (stack, heap, and mmap allocation randomization)

Check ASLR
```bash
# sysctl kernel.randomize_va_space
kernel.randomize_va_space = 2

# cat /proc/sys/kernel/randomize_va_space
2
```

Change ASLR

```bash
# sysctl -w kernel.randomize_va_space=0

# echo 0 > /proc/sys/kernel/randomize_va_space
```

## Non-Executable Bit (NX)

This feature disallows code execution from marked memory pages/segments. It is also referred to as W\^X (W XOR X) due to the fact that the pages marked with this feature could either be writable or executable but not both at the same time. When enabled, a process’s memory allocations, that do not contain instructions, will have only rw- permissions assigned to them by default. As such, even if an attacker successfully injects code into a writable memory region through an overflow bug, an attempt to execute code from this section would still fail. NX is enabled through the MMU by setting bit 63 of the page directory entry. The important thing to note here is that this feature is available only on those systems that have 64-bit capability or on those systems that use a [PAE-enabled kernel](https://en.wikipedia.org/wiki/Physical_Address_Extension). This is because on a regular 32-bit kernel without PAE support, a page directory entry is just 32-bit wide and hence there is no room to store additional meta-information about memory pages it points to. The [Exec Shield](https://en.wikipedia.org/wiki/Exec_Shield) and [Grsecurity](https://en.wikipedia.org/wiki/Grsecurity) set of kernel patches could also be used to simulate this behavior when the above requirements could not be met.

The default command-line from gcc disables executable stack markings enabling safeguards and makes an application immune to stack-based execution and other such attacks even if the developer fails to include them during compilation.

While compiling with gcc we can pass the following flag to request the linker to mark program stack as executable.

```-z execstack```


# Stack Canaries / Stack-Smashing Protection (SSP)

Stack Canaries are a protection feature that safeguard critical program metadata information located on call stack. When enabled, a random canary value is placed on the stack, just below the saved registers from the function prologue. Before a program returns control to its parent, the saved canary value is checked. Any attempts to overwrite the saved return address on the stack will also overwrite the saved cookie and as such the above check would fail. In such cases, the **__stack_chk_fail** function is called, which displays a friendly stack smashing detected message and aborts the execution of the program. This mitigation technique also reorders the placement of local variables on the stack. This is done to ensure that any variable, that directly influences the program control and redirects its normal flow, is placed below a buffer that accepts user-supplied input. Such a placement prevents overwriting of variables placed adjacent to buffers. 

The following options enable/disable this check:
* enable checks for functions with character buffers of size 8B or higher
  ```-fstack-protector```
* enable checks for all functions (recommended)
  ```-fstack-protector-all: ```
* disable stack protection checks
  ```-fno-stack-protector: ```
* emit warnings for all unprotected functions (recommended)
  ```-Wstack-protector```
* modifies the default 8B buffer lengthGCC versions 4.x include SSP techniques in their native implementations. Prior 3.x versions had this feature enabled through a patch.
  ```--param=ssp-buffer-size=<size_in_bytes>```
