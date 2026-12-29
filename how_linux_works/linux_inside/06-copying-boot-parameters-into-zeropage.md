# **Copying Boot Parameters into the Zeropage**

## **1. Overview**

During the early stages of Linux kernel initialization, the kernel needs to obtain information supplied by the bootloader.

This information includes:

- Kernel boot parameters.
    
- Kernel command-line arguments.
    
- Memory-related information.
    
- Other configuration details required during boot.
    

Linux stores this information in a structure called `boot_params`, commonly associated with the **zeropage**.

The `boot_params` structure is defined in [bootparam]([linux/arch/x86/include/uapi/asm/bootparam.h at master · torvalds/linux · GitHub](https://github.com/torvalds/linux/blob/master/arch/x86/include/uapi/asm/bootparam.h#L113)):

```
arch/x86/include/uapi/asm/bootparam.h
```

## **2. The** `boot_params` **Structure**

The `boot_params` structure contains a field called `hdr`, which is of type `struct setup_header`.

Conceptually:

```
struct boot_params {
    struct setup_header hdr;
    // Other boot-related information
};
```

The `setup_header` structure contains fields defined by the Linux x86 boot protocol.

These fields are populated from two sources:

1. **Bootloader:** Supplies boot-time information.
    
2. **Kernel build time:** Some header fields are populated when the kernel is compiled.
    

The kernel uses this structure to access the information needed during its early initialization.

## **3. The** `copy_boot_params()` **Function**

The first function called from the kernel's `main()` routine is:

```c
copy_boot_params();
```

Its implementation performs two important operations:

1. Copies the `setup_header` from the `hdr` symbol (defined in [`header.S`]([linux/arch/x86/boot/header.S at master · torvalds/linux · GitHub](https://github.com/torvalds/linux/blob/master/arch/x86/boot/header.S#L281))) into `boot_params.hdr`.
    
2. Updates the kernel command-line pointer if the kernel was loaded using the older command-line protocol.
    

The header is copied using `memcpy()` defined in [copy.s]([linux/arch/x86/boot/copy.S at master · torvalds/linux · GitHub](https://github.com/torvalds/linux/blob/master/arch/x86/boot/copy.S)).

Conceptually, the operation looks like this:

```c
memcpy(&boot_params.hdr, &hdr, sizeof(hdr));
```
- NOTE: This is different function thatn  the one we call in ordinary C program, even if the functionality is same. The C version is a completely separate implementation in glibc.

Breaking down the arguments:

|Argument|Meaning|
|---|---|
|`&boot_params.hdr`|Destination address|
|`&hdr`|Source address|
|`sizeof(hdr)`|Number of bytes to copy|

**Important:** The kernel is still executing in its early setup environment. Although we are now looking at C code, some underlying routines are implemented directly in assembly.

## **4. Understanding the Assembly Implementation of** `memcpy()`

The implementation is located in:

```
arch/x86/boot/copy.S
```

Source:

```assembly
GLOBAL(memcpy)
    pushw   %si
    pushw   %di
    movw    %ax, %di
    movw    %dx, %si
    pushw   %cx
    shrw    $2, %cx
    rep; movsl
    popw    %cx
    andw    $3, %cx
    rep; movsb
    popw    %di
    popw    %si
    retl
ENDPROC(memcpy)
```

Let's break this down.

### **4.1 Function declaration macros**

The function starts and ends with two macros:

```
GLOBAL(memcpy)
...
ENDPROC(memcpy)
```

`GLOBAL`

Defined in:

```
arch/x86/include/asm/linkage.h
```

It declares the symbol as globally visible using the assembler's `.globl` directive and defines its label.

`ENDPROC`

Defined in:

```
include/linux/linkage.h
```

It marks the symbol as a function and provides its size information to the assembler.

These macros help the assembler and linker identify function symbols correctly.

### **4.2 Calling convention: fastcall**

The early x86 setup code uses a `fastcall` calling convention for routines in `copy.S`.

Unlike conventional C calling conventions that pass arguments through the stack, this convention passes the arguments through registers.

For our `memcpy()` call:

```c
memcpy(&boot_params.hdr, &hdr, sizeof(hdr));
```

The arguments are passed as follows:

|Register|Argument|Purpose|
|---|---|---|
|`AX`|`&boot_params.hdr`|Destination address|
|`DX`|`&hdr`|Source address|
|`CX`|`sizeof(hdr)`|Number of bytes to copy|

This is important because the assembly implementation reads the function arguments directly from these registers.

### **4.3 Step-by-step assembly walkthrough**

**Step 1: Preserve existing register values**

```assembly
pushw %si
pushw %di
```

The `SI` and `DI` registers are saved on the stack because the function will modify them.

- `SI`: Source index register.
    
- `DI`: Destination index register.
    

**Step 2: Initialize source and destination pointers**

```assembly
movw %ax, %di
movw %dx, %si
```

The destination and source addresses are transferred into the registers used by the string-copy instructions.

```
DI = Destination address (&boot_params.hdr)
SI = Source address      (&hdr)
```

**Step 3: Preserve the original copy size**

```assembly
pushw %cx
```

The original size is saved because `CX` will be modified during the copying operation.

**Step 4: Calculate the number of 4-byte units**

```assembly
shrw $2, %cx
```

`shr` performs a logical right shift.

Shifting right by two bits is equivalent to dividing an unsigned integer by four.

For example:

```assembly
CX = 20 bytes

20 >> 2 = 5
```

This calculates how many complete 4-byte units can be copied.

**Step 5: Copy complete 4-byte units**

```assembly
rep; movsl
```

`MOVSL` copies a 4-byte (32-bit) value from the memory location pointed to by `SI` into the location pointed to by `DI`.

After each copy:

- `SI` advances by 4 bytes.
    
- `DI` advances by 4 bytes.
    
- `CX` decreases by 1.
    

The `REP` prefix repeats the instruction until `CX` becomes zero.

For example, if the original size was 20 bytes:

```
CX = 5

Copy 4 bytes
Copy 4 bytes
Copy 4 bytes
Copy 4 bytes
Copy 4 bytes

Total = 20 bytes
```

**Step 6: Restore the original size**

```assembly
popw %cx
```

The original size is restored from the stack.

We need it to calculate how many bytes remain after copying complete 4-byte units.

**Step 7: Calculate remaining bytes**

```assembly
andw $3, %cx
```

The bitwise AND operation with `3` extracts the remainder after division by four.

Equivalent to:

```
remaining_bytes = original_size % 4;
```

For example:

```
Original size = 22 bytes

22 % 4 = 2

Remaining bytes = 2
```

**Step 8: Copy remaining bytes**

```
rep; movsb
```

`MOVSB` copies a single byte from the address pointed to by `SI` into the address pointed to by `DI`.

`REP` repeats this operation `CX` times.

This handles any remaining bytes that could not be copied in complete 4-byte units.

**Step 9: Restore registers and return**

```assembly
popw %di
popw %si
retl
```

The original values of `DI` and `SI` are restored from the stack.

Finally, `retl` returns control to the calling function.

## **5. Visualizing the memcpy() operation**

Consider copying 22 bytes.

COPY OPERATION
![alt](./images/01-memcpy-visualization.png)


The implementation optimizes copying by handling complete 4-byte units first and then copying any remaining bytes individually.

## **6. Important Assembly Instructions**

|Instruction|Description|
|---|---|
|`pushw`|Pushes a 16-bit value onto the stack.|
|`popw`|Pops a 16-bit value from the stack.|
|`movw`|Moves a 16-bit value.|
|`shrw`|Performs a logical right shift on a 16-bit value.|
|`andw`|Performs a bitwise AND on a 16-bit value.|
|`movsl`|Copies a 4-byte value from source to destination.|
|`movsb`|Copies a single byte from source to destination.|
|`rep`|Repeats a string instruction according to the count in `CX` (in this 16-bit address-size environment).|
|`retl`|Returns from the function using a near return with a 32-bit return address.|

## **7. Key Takeaways**

- `boot_params` is the structure used to hold important boot-time information.
    
- `boot_params.hdr` contains the kernel's setup header.
    
- `copy_boot_params()` copies the setup header from `hdr` into `boot_params.hdr`.
    
- `memcpy()` is implemented in assembly in `arch/x86/boot/copy.S`.
    
- The early setup code uses register-based argument passing for this routine.
    
- `SI` and `DI` hold the source and destination addresses.
    
- `MOVSL` handles complete 4-byte units.
    
- `MOVSB` handles the remaining bytes.
    
- `REP` repeats the string-copy instructions using `CX` as the counter.