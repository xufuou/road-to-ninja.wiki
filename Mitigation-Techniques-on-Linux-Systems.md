Common mitigations techniques:
* ASLR
* NX
* FORTIFY_SOURCE
* RELRO
* PIE

Except for ASLR, which effects system-wide configuration, all of the other techniques are user-space mitigation features that have to be enabled on a per-binary basis.

## ASLR - Address Space Layout Randomization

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

