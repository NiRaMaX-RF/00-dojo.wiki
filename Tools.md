Here's a list of tools useful for exploitation.

* pwntools

    > Pwntools is a set of tools and a python library designed to simplify the process of exploitation in CTF competitions as much as possible, while also enhancing the readability of the exploit code. \
Tools used to interact with the program, parse elf files, create shellcodes and rop chains, create cyclic patterns to find offsets and ... \
You can learn about it from the first module in this dojo.
* gdb

    > GDB is used to debug programs which can be used to check system registers and memory states at any point in the lifetime of the program, it can also be used to reverse engineer programs using the assembly codes and dynamic analysis of the runtime.
    * pwndbg

        > A comprehensive set of tools to supercharge GDB, tools like showing the context automatically, showing the flags and visualize if conditional jumps are going to be taken or not. \
But also there are other tools to find out stuff like vm mappings, finding pointers in address spaces pointing to others and ...
    * gef
        > Something similar to pwndbg but way smaller and lighter to run, also has a lot less features.
* decompilers
    * ida
    * binary ninja
    * ghidra
    * [dogbolt](https://dogbolt.org)
