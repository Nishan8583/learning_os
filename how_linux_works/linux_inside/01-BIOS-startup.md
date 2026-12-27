# **Linux Boot Process – Reset Vector, BIOS and MBR Boot Sector**

These notes continue from the previous section on x86 Real Mode and memory segmentation.

The focus here is understanding how the CPU starts executing BIOS firmware, how BIOS finds a bootable device, and how execution eventually reaches the bootloader.

## **1. CPU Reset State – Understanding CS**

Recall that after a hardware reset, the CPU has predefined register values:

|Register|Value|
|---|---|
|CS selector|`0xF000`|
|CS base address|`0xFFFF0000`|
|EIP|`0x0000FFF0`|

There is something interesting about the CS register.

### **CS has two parts**

The Code Segment (CS) register consists of:

1. **Visible segment selector:** The value software can read, such as `0xF000`.
    
2. **Hidden base address:** The internal base address associated with the segment.
    

Normally, in Real Mode:

```
CS base = CS selector * 16
```

For example:

```
CS selector = 0x2000

CS base = 0x2000 * 16
        = 0x20000
```

However, hardware reset is a special case.

After reset:

```
CS selector = 0xF000
CS base     = 0xFFFF0000
```

The hidden base address is not calculated using the normal Real Mode segmentation formula.

The processor uses this special base address until CS is changed.

**Important distinction:** The visible CS selector and its hidden base address do not necessarily correspond to the normal Real Mode calculation immediately after reset.

## **2. Reset Vector – Where CPU Execution Begins**

The CPU calculates its initial instruction address by adding the CS base address to the instruction pointer (EIP).

```
CS base address = 0xFFFF0000
EIP             = 0x0000FFF0
                  ----------
Physical address = 0xFFFFFFF0
```

Mathematically:

$$  
0xFFFF0000 + 0xFFF0 = 0xFFFFFFF0  
$$

The resulting address is called the **Reset Vector**.

**Key concept**

The Reset Vector is the memory location where the CPU expects to find its first instruction after a hardware reset.

Notice:

```
Reset Vector = 0xFFFFFFF0

              4 GB - 16 bytes
```

### **What happens at the Reset Vector?**

The Reset Vector contains a jump instruction that transfers execution to the BIOS firmware entry point.

`Why a jump?`

The Reset Vector is only 16 bytes below the 4 GB address boundary. There isn't enough room to store the entire BIOS initialization code there.

Instead, the CPU executes a small jump instruction that redirects execution to the actual firmware code. (From What I understand, from hear on out the Real Mode Addressing formuale is used now)

### **Example from coreboot**

```asm
.section ".reset"
.code16
.globl reset_vector

reset_vector:
    .byte 0xe9
    .int _start - ( . + 2 )
```

Understanding the important parts:

|Assembly|Meaning|
|---|---|
|`.section ".reset"`|Places the code in the reset section.|
|`.code16`|Assembler generates 16-bit instruction encoding.|
|`.globl reset_vector`|Makes the reset_vector symbol globally visible.|
|`.byte 0xe9`|Writes the opcode for a near relative jump in 16-bit mode.|
|`.int _start - ( . + 2 )`|Encodes the relative displacement to `_start`.|

The instruction jumps to `_start`, where the BIOS initialization code begins.

### **Where is this reset section located?**

The coreboot linker script defines:

```
SECTIONS {
    _ROMTOP = 0xfffffff0;

    . = _ROMTOP;

    .reset : {
        *(.reset)
        . = 15;
        BYTE(0x00);
    }
}
```

This places the reset section at:

```
0xFFFFFFF0
```

The section occupies 16 bytes, ending at:

```
0xFFFFFFFF
```

The CPU begins execution at the first byte of this section.

```
       RESET VECTOR REGION (16 bytes)

0xFFFFFFF0  +-----------------------+
            |                       |
            |  JMP instruction      |  <-- CPU starts here
            |                       |
            |  Remaining bytes      |
            |                       |
0xFFFFFFFF  +-----------------------+
```
## **3. BIOS Initialization and Boot Device Discovery**

Once execution reaches the BIOS firmware, the BIOS begins initializing and checking the hardware.

After initialization, it needs to find a bootable device.

The BIOS uses a configured **boot order** to determine which devices it should try.

For example:

```
Boot order:

1. USB drive
2. Hard drive
3. CD/DVD drive
4. Network
```

The actual order depends on the BIOS configuration.

### **Finding a boot sector**

When BIOS attempts to boot from a hard drive using an MBR partition layout, it looks for the Master Boot Record (MBR) in the first sector of the disk.

The first sector is 512 bytes.

Its layout is:

```
        MBR - First disk sector (512 bytes)

+---------------------------------------+
|                                       |
|         Bootloader code               |
|                                       |
|              446 bytes                |
|                                       |
+---------------------------------------+
|                                       |
|          Partition table              |
|                                       |
|               64 bytes                |
|                                       |
+---------------------------------------+
|                                       |
|          Boot signature               |
|                                       |
|                2 bytes                |
|                                       |
+---------------------------------------+

Total: 446 + 64 + 2 = 512 bytes
```

The last two bytes are:

```
0x55 0xAA
```

These are the boot signature (also called the MBR signature).

The BIOS checks this signature to identify a bootable sector.

**Important:** The MBR contains both bootloader code and partition information. It is not entirely occupied by bootloader code.

## **4. Understanding a Real MBR Boot Sector**

Let's look at a minimal bootloader written in x86 assembly.

```
; Intel Assembly syntax

[BITS 16]
[ORG 0x7c00]

boot:
    mov al, '!'
    mov ah, 0x0e
    mov bh, 0x00
    mov bl, 0x07
    int 0x10

    jmp $

times 510-($-$$) db 0

db 0x55
db 0xaa
```

This small program prints `!` on the screen and then enters an infinite loop.

Let's break it down.

### **A. CPU execution mode**

```
[BITS 16]
```

Tells NASM to generate 16-bit instruction encodings.

This is necessary because the CPU is executing in Real Mode.

### **B. Origin address**

```
[ORG 0x7c00]
```

Tells the assembler to assume that the program will be loaded at memory address `0x7C00`.

Why `0x7C00`?

The traditional PC BIOS loads the boot sector into memory at this address before transferring execution to it.

Important distinction:

- `ORG` does not physically load the program into memory.
    
- It tells the assembler what address to assume when calculating addresses and references.
    

### **C. Printing a character**

```
mov al, '!'
mov ah, 0x0e
mov bh, 0x00
mov bl, 0x07

int 0x10
```

This uses a BIOS interrupt to print a character.

|Register|Purpose|
|---|---|
|AH|`0x0E`: BIOS teletype output function|
|AL|Character to print (`!`)|
|BH|Display page|
|BL|Text attribute|

`int 0x10` invokes the BIOS video services.

The BIOS handles the actual display operation.

**Interesting:** Instead of directly manipulating video hardware, our bootloader can use BIOS-provided functionality through software interrupts.

### **D. Infinite loop**

```
jmp $
```

`$` represents the current assembly location.

The instruction jumps to itself, creating an infinite loop.

This prevents execution from continuing into the remaining padding and signature bytes.

### **E. Filling the remaining bytes**

```
times 510-($-$$) db 0
```

This tells NASM to fill the remaining space with zeros until the binary reaches 510 bytes.

- `$` represents the current assembly position.
    
- `$$` represents the beginning of the current section.
    
- `$ - $$` calculates how many bytes have already been assembled.
    

### **F. Boot signature**

```
db 0x55
db 0xaa
```

Writes the final two bytes of the boot sector.

```
0x55 0xAA
```

These bytes identify the sector as a bootable sector to legacy BIOS firmware.

The resulting binary is exactly 512 bytes.

## **5. Building and Running the Bootloader**

The article uses NASM and QEMU.

### **Assemble the binary**

```
nasm -f bin boot.nasm
```

Explanation:

- `nasm`: Netwide Assembler.
    
- `-f bin`: Generate a flat binary instead of an object file.
    
- `boot.nasm`: Input assembly source.
    

The output is a raw binary file named `boot`.

### **Run it using QEMU**

```
qemu-system-x86_64 boot
```

QEMU treats the supplied binary as a bootable disk image.

Because our binary satisfies the boot-sector requirements, QEMU can execute it as a legacy BIOS boot sector.

Expected result:

```
!
```

The exclamation mark is printed through the BIOS video interrupt.

### **Inspecting the binary with objdump**

```
objdump -D -b binary -mi386 -Maddr16,data16,intel boot
```

Options:

|Option|Meaning|
|---|---|
|`-D`|Disassemble all sections.|
|`-b binary`|Treat input as a raw binary.|
|`-mi386`|Use the i386 architecture.|
|`-Maddr16`|Decode addresses using 16-bit addressing.|
|`-Mdata16`|Decode operands using 16-bit data defaults.|
|`-Mintel`|Use Intel assembly syntax.|

This lets us inspect the machine instructions generated by NASM.

### **Real-world bootloader vs our example**

Our example is deliberately minimal.

A real MBR typically contains:

- Initial bootloader code.
    
- A partition table.
    
- The boot signature.
    

The actual bootloader code is responsible for continuing the boot process.

At this point, BIOS transfers execution to the bootloader.

## **6. Real Mode Memory Addressing – Revisiting the 1 MB Limit**

Recall the Real Mode physical address formula:

$\[ \boxed{\text{Physical Address} = (\text{Segment} \times 16) + \text{Offset}} \]$


Both the segment and offset are 16-bit values.

The maximum values are:

```
Segment = 0xFFFF
Offset  = 0xFFFF
```

Calculating:

$$  
(0xFFFF x  16) + 0xFFFF  
$$

$$  
= 0x10FFEF  
$$

However, the original 8086 processor had a 20-bit address bus.

A 20-bit address bus can represent:

$$  
2^20 = 1,048,576 \text = 1 \text  
$$

Its address range is:

```
0x00000 - 0xFFFFF
```

The calculated address `0x10FFEF` exceeds this range.

This is where the A20 address line becomes relevant.

When A20 is disabled, the 21st address bit is masked, causing addresses beyond the original 1 MB boundary to wrap around.

When A20 is enabled, those addresses can be accessed.

## **7. Real Mode Memory Map**

The first megabyte of memory has historically been divided into specific regions.

Understanding this layout is important because BIOS, bootloaders and early operating-system code need to work within these memory regions.

```
             REAL MODE MEMORY MAP
             (First 1 MB of memory)

+-----------------------------------+ 0x100000
|                                   |
|           System BIOS             |
|                                   |
+-----------------------------------+ 0x0F0000
|                                   |
|          BIOS Shadow Area         |
|                                   |
+-----------------------------------+ 0x0C8000
|                                   |
|          Video ROM BIOS           |
|                                   |
+-----------------------------------+ 0x0C0000
|                                   |
|          Video RAM (VRAM)          |
|                                   |
|  0xB8000 - 0xBFFFF: Color Video    |
|  0xB0000 - 0xB7777: Monochrome    |
|                                   |
+-----------------------------------+ 0x0A0000
|                                   |
|              Unused               |
|                                   |
+-----------------------------------+ 0x07E00
|                                   |
|          Our Bootloader           |
|                                   |
|          0x7C00 - 0x7DFF          |
|                                   |
+-----------------------------------+ 0x07C00
|                                   |
|              Unused               |
|                                   |
+-----------------------------------+ 0x00500
|                                   |
|          BIOS Data Area            |
|                                   |
+-----------------------------------+ 0x00400
|                                   |
|    Real Mode Interrupt Vector      |
|              Table                |
|                                   |
+-----------------------------------+ 0x00000
```

### **Memory map reference**

|Address range|Purpose|
|---|---|
|`0x00000000–0x000003FF`|Real Mode Interrupt Vector Table (IVT)|
|`0x00000400–0x000004FF`|BIOS Data Area (BDA)|
|`0x00000500–0x00007BFF`|Unused|
|`0x00007C00–0x00007DFF`|Bootloader|
|`0x00007E00–0x0009FFFF`|Unused|
|`0x000A0000–0x000BFFFF`|Video RAM|
|`0x000B0000–0x000B7777`|Monochrome video memory|
|`0x000B8000–0x000BFFFF`|Color video memory|
|`0x000C0000–0x000C7FFF`|Video ROM BIOS|
|`0x000C8000–0x000EFFFF`|BIOS Shadow Area|
|`0x000F0000–0x000FFFFF`|System BIOS|

Note that the monochrome and color video memory ranges are subdivisions of the larger video memory region.

### **Two important memory regions**

**Real Mode Interrupt Vector Table (IVT)**

The IVT contains pointers to interrupt handlers.

When software invokes an interrupt, the CPU uses the corresponding IVT entry to locate the handler.

For example:

```
int 0x10
```

Invokes BIOS video services through interrupt vector `0x10`.

**BIOS Data Area (BDA)**

The BDA contains information maintained by BIOS about the system.

It includes hardware-related information such as keyboard status, display configuration and other system data.

## **8. How Can the CPU Access BIOS at 0xFFFFFFF0?**

There is an interesting contradiction:

1. The CPU starts executing at `0xFFFFFFF0`.
    
2. Real Mode traditionally has a 1 MB addressable memory space on the original 8086.
    
3. `0xFFFFFFF0` is nowhere near the first megabyte.
    

So how does the CPU access its first instruction?

The answer is **memory-mapped ROM**.

The BIOS firmware is stored in non-volatile ROM or flash memory, not ordinary RAM.

The motherboard chipset maps this firmware into the processor's physical address space.

According to the coreboot documentation, the following region is mapped:

```
0xFFFE0000 - 0xFFFFFFFF

128 KB ROM mapped into address space
```

This means the CPU can access BIOS firmware at high physical addresses.

The reset vector at `0xFFFFFFF0` falls within this mapped region.

Key concept

**The CPU's first instruction is fetched from firmware mapped into its address space, not from ordinary RAM.**

This is why the CPU can begin executing BIOS code even though normal Real Mode memory addressing is associated with the first megabyte.

## **9. Complete Boot Sequence So Far**

Let's connect everything we've learned.

```
                 POWER BUTTON
                      |
                      v
              Motherboard + PSU
                      |
                      v
                Power Good
                      |
                      v
                  CPU RESET
                      |
                      v
               CPU enters Real Mode
                      |
                      v
              CS = 0xF000
              CS Base = 0xFFFF0000
              EIP = 0xFFF0
                      |
                      v
              RESET VECTOR (The Reset Vector is the memory location where the CPU expects to find its first instruction after a hardware reset.)
               0xFFFFFFF0
                      |
                      v
             BIOS firmware jump
                      |
                      v
              BIOS initialization
                      |
                      v
              Hardware detection
                      |
                      v
              Boot device discovery
                      |
                      v
                Find boot sector
                      |
                      v
              Load MBR into RAM
                at 0x7C00
                      |
                      v
             Execute bootloader
```

## **10. Key Takeaways**

|Concept|What to remember|
|---|---|
|CS register|Contains a visible selector and hidden base address.|
|Reset state|CS has a special hidden base after hardware reset.|
|Reset Vector|`0xFFFFFFF0`, where the CPU starts executing firmware.|
|BIOS|Initializes hardware and searches for a bootable device.|
|MBR|First 512-byte sector of a disk using the MBR partition layout.|
|Boot signature|`0x55AA`, stored as bytes `0x55` and `0xAA`.|
|`0x7C00`|Conventional address where BIOS loads the boot sector.|
|A20|Controls access to addresses beyond the original 1 MB boundary.|
|Memory-mapped ROM|Allows BIOS firmware to be accessible at high physical addresses.|
|IVT|Stores Real Mode interrupt handler pointers.|
|BDA|Stores BIOS-maintained system information.|

### **Things worth investigating next**

As you continue through the boot process, these concepts will become increasingly important:

1. **BIOS interrupts:** How software interrupts work and how BIOS provides hardware services.
    
2. **IVT:** How the CPU resolves an interrupt into an actual handler address.
    
3. **A20 gate:** Why enabling A20 was necessary for accessing memory beyond 1 MB.
    
4. **Memory-mapped ROM:** How the chipset maps firmware into physical memory.
    
5. **MBR bootloader:** How execution transitions from BIOS to the bootloader and eventually to the Linux kernel.
    

**The big picture:** We now understand how the CPU gets its first instruction from firmware, how BIOS finds a bootable disk, and how it transfers execution to the bootloader.
