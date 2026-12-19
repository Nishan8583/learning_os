[source](https://github.com/0xAX/linux-insides/blob/master/Booting/linux-bootstrap-1.md#](https://github.com/0xAX/linux-insides/blob/master/Booting/linux-bootstrap-1.md#the-beginning-of-the-kernel-setup-stage))
# **Linux Kernel Boot — Beginning of Kernel Setup Stage**

## **1. Understanding the** `.bss` **section first**

Before looking at the kernel boot process, we need to understand how a program's memory is organized.

When a program is compiled, its executable contains different sections. These sections organize the program's instructions and data.

Some important sections are:

|Section|Purpose|
|---|---|
|`.text`|Contains executable machine instructions (program code).|
|`.rodata`|Contains read-only data, such as string literals and constants.|
|`.data`|Contains initialized global and static variables.|
|`.bss`|Contains uninitialized global and static variables, which must start at zero.|

### **What exactly is** `.bss`**?**

`.bss` stands for **Block Started by Symbol**.

It is a section reserved for statically allocated variables that are either:

- Explicitly initialized to zero.
    
- Not explicitly initialized at all.
    

In both cases, these variables are expected to start with a value of zero.

Consider this C example:

```c
#include <stdio.h>

int global_a = 10;  // .data
int global_b;       // .bss
int global_c = 0;   // .bss

void example(void) {
    static int counter; // .bss
}
```

The compiler and linker organize these variables into their appropriate sections.

**Important:** Local variables that are not `static` are not stored in `.bss`. They typically live on the stack.

### **Why have a separate** `.bss` **section?**

Imagine declaring a global array:

```c
int large_array[1000000];
```

This array requires:

\[ 1,000,000 \times 4 = 4,000,000 \text{ bytes} \]

That's approximately 4 MB.

If the executable had to physically contain four million zero bytes just to represent this array, it would unnecessarily increase the executable's file size.

Instead, the executable records information about the `.bss` section, including its required size, without storing all those zero bytes in the file.

The loader reserves the required memory and initializes it to zero before the program uses it.

**Simplified executable layout**

**.text**

Machine instructions

**.data**

Initialized global/static variables

**.bss**

Space reserved for zero-initialized global/static variables

Conceptual sections of an executable, not their exact physical memory layout.

### **How can you inspect** `.bss` **yourself?**

On Linux, compile a small C program:

```c
#include <stdio.h>

int initialized = 100;
int uninitialized;
int explicitly_zeroed = 0;

int main(void) {
    printf("%d\n", uninitialized);
    return 0;
}
```

Inspect its sections:

```
gcc -o test test.c

readelf -S test
```

Look for:

- `.data`
    
- `.bss`
    
- `.text`
    
- `.rodata`
    

You can also inspect the executable's section sizes:

```
size test
```

One interesting detail: `.bss` is typically represented as `NOBITS` in ELF files. This means it occupies memory when loaded but doesn't occupy corresponding bytes in the executable file.

## **2. Beginning the Linux kernel setup stage**

The bootloader has now:

1. Loaded the Linux kernel and kernel setup code into memory.
    
2. Filled in the required kernel header fields.
    
3. Jumped to the kernel's entry point.
    

At this point, execution has reached the Linux kernel image.

However, the actual kernel initialization hasn't started yet. We are executing the early kernel setup code.

The early setup code needs to:

1. Transition from real mode to protected mode.
    
2. Transition into long mode.
    
3. Configure the kernel decompressor.
    
4. Decompress the kernel.
    
5. Transfer execution to the decompressed kernel.
    

The setup code begins in:

```
arch/x86/boot/header.S
```

At the `_start` symbol.

### **2.1 Initial entry point**

The relevant assembly:

```assembly
_start:
    .byte 0xeb
    .byte start_of_setup-1f

1:
    .ascii "HdrS"
```

The first byte, `0xEB`, represents the x86 short relative jump instruction (`JMP`).

The second byte specifies the relative offset to jump to.

The `1f` syntax means the next occurrence of the label `1` in the assembly source.

The execution flow is:

```assembly
_start
   |
   v
JMP instruction (0xEB)
   |
   v
Skip the header
   |
   v
start_of_setup
```

Why skip the header?

Because the header contains metadata required by the bootloader. It isn't executable code that should be processed sequentially.

### **2.2 Where does execution start?**

According to the Linux x86 boot protocol, the kernel entry point is located at a `0x200` byte offset from the beginning of the real-mode kernel image.

GRUB loads the kernel setup code at physical address:

```
0x90000
```

In real mode, physical addresses are calculated using:

\[ Physical = (CS \times 16) + IP \]

GRUB configures:

```
CS = 0x9020
IP = 0
```

Therefore:

\[ Physical = (0x9020 \times 16) + 0 \]

```
Physical = 0x90200
```

This is exactly `0x200` (512 bytes) after the beginning of the loaded image.

## **3. Unifying the segment registers**

Once execution reaches `start_of_setup`, the kernel performs some initial setup operations.

```
.section ".entrytext", "ax"

start_of_setup:
    movw %ds, %ax
    movw %ax, %es
    cld
```

Let's understand what's happening.

### **Segment registers**

In x86 real mode, segment registers help determine memory addresses.

Some important segment registers:

|Register|Purpose|
|---|---|
|`CS`|Code segment|
|`DS`|Data segment|
|`ES`|Extra segment|
|`SS`|Stack segment|

The kernel executes:

```
movw %ds, %ax
movw %ax, %es
```

This copies the value of `DS` into `ES`.

The goal is to ensure:

```
DS = ES
```

Why?

Because later, the kernel uses string instructions to clear the `.bss` section.

Those instructions use `ES` as their destination segment.

Making sure the segment registers agree ensures the memory operation targets the intended location.

### **What does** `cld` **do?**

```
cld
```

`CLD` means Clear Direction Flag.

The Direction Flag (DF) controls how certain string instructions move through memory.

- DF = 0: Increment the destination/source pointers.
    
- DF = 1: Decrement the destination/source pointers.
    

The kernel clears this flag to ensure string operations move forward through memory.

This matters because the kernel will shortly use `rep stosl` to zero memory.

## **4. Setting up the stack**

Before transitioning into C code, the kernel needs a valid stack.

Remember that the stack is used for things such as:

- Local variables.
    
- Function call information.
    
- Return addresses.
    
- Saved registers.
    

The stack grows downward on x86: pushing values decreases the stack pointer.

### **4.1 Checking the stack segment**

The kernel first checks whether `SS` and `DS` are equal.

```
movw %ss, %dx
cmpw %ax, %dx
movw %sp, %dx
je 2f
```

Here:

- `SS` contains the stack segment.
    
- `DS` contains the data segment.
    
- `SP` contains the stack pointer.
    

The kernel checks whether the stack segment is valid.

The source comments mention that older versions of the LILO bootloader could invoke the kernel with different `SS` and `DS` values.

For simplicity, assume they are already equal.

### **4.2 Aligning the stack pointer**

The kernel then executes:

```
2:
    andw $~3, %dx
    jnz 3f
    movw $0xfffc, %dx

3:
    movw %ax, %ss
    movzwl %dx, %esp
    sti
```

Let's break this down.

**First:**

```
andw $~3, %dx
```

This aligns the stack pointer down to a four-byte boundary.

Why four bytes?

The setup code uses four-byte values, so aligning the stack ensures that stack accesses are properly aligned.

**Second:**

```
jnz 3f
movw $0xfffc, %dx
```

If the resulting stack pointer is zero, the kernel sets it to `0xFFFC`.

This ensures the stack pointer doesn't start at zero.

**Third:**

```
movw %ax, %ss
movzwl %dx, %esp
```

- Sets the stack segment to the value stored in `AX`.
    
- Sets `ESP` using the zero-extended value of `DX`.
    

**Finally:**

```
sti
```

Enables maskable hardware interrupts.

The kernel now has a usable stack.

### **Stack layout**

```
Higher memory addresses
        |
        v
+----------------------+
|                      |
|      Stack space     |
|                      |
+----------------------+
         ^
         |
        ESP
         |
         |  Stack grows
         |  downward
         v
Lower memory addresses
```

## **5. BSS setup — clearing the** `.bss` **section**

Now we reach the important part.

Before transitioning into C code, the kernel must:

1. Verify its setup signature.
    
2. Clear the `.bss` section.
    

### **5.1 Verifying the setup signature**

```
cmpl $0x5a5aaa55, setup_sig
jne setup_bad
```

The kernel compares the `setup_sig` value against a predefined magic number:

```
0x5A5AAA55
```

If the values don't match, execution jumps to `setup_bad`.

This is a sanity check to ensure the expected kernel setup image is loaded.

### **5.2 Why does the kernel need to clear** `.bss`**?**

Recall what `.bss` contains:

- Global variables without explicit initial values.
    
- Static variables without explicit initial values.
    
- Variables explicitly initialized to zero.
    

These variables must start at zero.

However, when the kernel setup code is loaded into memory, there is no guarantee that the memory reserved for `.bss` already contains zeros.

Unlike a normal user-space executable loader, the bootloader isn't necessarily responsible for initializing this section.

Therefore, the kernel setup code must explicitly zero it before entering higher-level C code.

There is another important detail.

The `.bss` section can extend beyond the memory occupied by the loaded setup image.

In other words, some of the `.bss` memory may not have been loaded from the executable at all.

This is why the kernel must initialize the entire section itself.

### **5.3 Inspecting the** `.bss` **section**

The article uses:

```
readelf -a arch/x86/boot/setup.elf | grep "bss"
```

Example output:

```
[12] .bss NOBITS 00003f00 004efc 001380 00 WA 0 0 32

145: 00005280 0 NOTYPE GLOBAL DEFAULT 12 __bss_end
169: 00003f00 0 NOTYPE GLOBAL DEFAULT 12 __bss_start
```

The important values are:

|Symbol|Address|
|---|---|
|`__bss_start`|`0x3F00`|
|`__bss_end`|`0x5280`|

These symbols mark the boundaries of the `.bss` memory region.

The kernel will clear the memory between these boundaries.

### **5.4 Calculating the size of** `.bss`

The size is:

$Size = End - Start$

$Size = 0x5280 - 0x3F00$

$Size = 0x1380 = 4992 \text{ bytes}$

So the kernel needs to clear 4992 bytes.

### **5.5 Understanding the assembly that clears** `.bss`

Here is the actual code:

```assembly
movw $__bss_start, %di
movw $_end+3, %cx
xorl %eax, %eax
subw %di, %cx
shrw $2, %cx
rep stosl
```

Let's understand every instruction.

**1. Set the destination address**

```assembly
movw $__bss_start, %di
```

Stores the starting address of `.bss` in `DI`.

`ES:DI` will be used as the destination address by the string instruction.

**2. Calculate the ending address**

```assembly
movw $_end+3, %cx
```

Loads the ending address plus three bytes into `CX`.

Why add three?

Because the kernel writes four bytes at a time.

Adding three ensures that the final partial group of bytes is also covered when calculating how many four-byte writes are needed.

**3. Set the value to zero**

```assembly
xorl %eax, %eax
```

XORing a register with itself produces zero.

Therefore:

```assembly
EAX = 0
```

This is the value that will be written into memory.

**4. Calculate how many writes are required**

```assembly
subw %di, %cx
shrw $2, %cx
```

First, calculate the difference between the ending and starting addresses.

Then shift right by two bits.

Shifting right by two is equivalent to dividing by four.

Why divide by four?

Because each `stosl` operation writes four bytes (one doubleword).

**5. Clear the memory**

```assembly
rep stosl
```

This is where the actual zeroing happens.

`STOSL`:

- Takes the value from `EAX`.
    
- Writes it to the memory address specified by `ES:DI`.
    
- Advances `DI` by four bytes because the Direction Flag is cleared.
    

`REP` repeats the instruction according to the count stored in `CX` (in this 16-bit setup context).

The result is that the entire `.bss` region is filled with zeros.

### **Visualizing the operation**

Suppose `.bss` starts at address `0x1000` and has 16 bytes.

Initially:

```
Address     Value
-----------------------
0x1000      ?? ?? ?? ??
0x1004      ?? ?? ?? ??
0x1008      ?? ?? ?? ??
0x100C      ?? ?? ?? ??
```

After `rep stosl`:

```
Address     Value
-----------------------
0x1000      00 00 00 00
0x1004      00 00 00 00
0x1008      00 00 00 00
0x100C      00 00 00 00
```

The `.bss` section is now initialized.

### **5.6 Translating the section addresses into physical addresses**

The article gives:

```
Kernel setup loaded at: 0x90000
```

The `.bss` symbols are offsets relative to the setup segment.

Therefore:

```
Physical __bss_start = 0x90000 + 0x3F00
                     = 0x93F00

Physical __bss_end   = 0x90000 + 0x5280
                     = 0x95280
```

The kernel clears the memory region beginning at `0x93F00` and ending at `0x95280`.

## **6. Transitioning into C code**

At this point, the kernel has:

- Unified its segment registers.
    
- Cleared the Direction Flag.
    
- Established a valid stack.
    
- Verified its setup signature.
    
- Cleared its `.bss` section.
    

It is now ready to execute C code.

The final instruction:

```
calll main
```

This transfers execution to the `main()` function located in:

```
arch/x86/boot/main.c
```

The early assembly setup is complete, and the kernel's C initialization begins.

## **7. Complete boot setup flow**

```
       Bootloader (GRUB 2)
                |
                v
       Load kernel into memory
                |
                v
       Jump to kernel entry point
                |
                v
          _start (header.S)
                |
                v
       Skip kernel header
                |
                v
        start_of_setup
                |
                v
     Unify segment registers
                |
                v
       Clear Direction Flag
                |
                v
          Setup stack
                |
                v
      Verify setup signature
                |
                v
        Clear .bss section
                |
                v
          calll main
                |
                v
       arch/x86/boot/main.c
                |
                v
      Continue kernel setup
```

## **Key takeaways**

1. `.bss` is a section reserved for uninitialized or zero-initialized global and static variables.
    
2. `.bss` doesn't need to store all its zero bytes in the executable file. Its size is recorded, and memory is initialized when loading.
    
3. The Linux bootloader doesn't necessarily zero the kernel setup's `.bss` region.
    
4. The kernel setup code explicitly clears `.bss` before entering C code.
    
5. `rep stosl` writes zero into memory four bytes at a time in this example.
    
6. The stack must be initialized before the kernel can safely execute C functions.
    

**A useful connection to your C learning:** This is essentially the low-level initialization that makes C's guarantee about zero-initialized global and static variables possible. In a normal Linux application, the executable loader handles this for you. During kernel boot, the kernel setup code has to take responsibility itself.
