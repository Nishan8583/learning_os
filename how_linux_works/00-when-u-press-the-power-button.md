# **Linux Boot Process – The Magic Power Button**

## **1. What happens when you press the power button?**

The boot process begins with hardware initialization, before the Linux kernel gets involved.

The sequence is:

1. **Power button pressed**
    
    The motherboard receives the power-on request.
    
2. **Power supply activated**
    
    The motherboard signals the PSU, which supplies the required electrical power to the computer.
    
3. **Power Good signal**
    
    Once the power supply provides stable power, it sends a Power Good signal to the motherboard.
    
4. **CPU reset**
    
    The motherboard allows the CPU to begin execution. The CPU enters its predefined reset state, initializing its registers to specific values.
    
5. **CPU begins executing instructions**
    
    The CPU starts in x86 Real Mode and begins executing firmware instructions.
    

**Important:** Linux is not running yet. The CPU starts executing firmware code, which eventually leads to the bootloader loading the Linux kernel.

```
        AC power connected
               |
               v
       PSU provides 5VSB
               |
               v
       Motherboard remains
          in standby
               |
               v
       You press power button
               |
               v
       Motherboard detects
        the button press
               |
               v
       Motherboard asserts
          PS_ON# signal
               |
               v
       PSU activates its
        main power rails
               |
               v
       PSU asserts PWR_OK
        (Power Good)
               |
               v
       Motherboard allows
       CPU startup sequence
```

### **Three important signals**

|Signal|Direction|Purpose|
|---|---|---|
|5VSB|PSU → Motherboard|Provides standby power even when the PC is off.|
|PS_ON#|Motherboard → PSU|Requests the PSU to activate its main outputs.|
|PWR_OK|PSU → Motherboard|Indicates that the main power outputs are stable.|

## **2. CPU reset state (x86)**

On 80386 and later x86 processors, the CPU starts with specific register values after a reset.

|Register|Initial value|
|---|---|
|IP (Instruction Pointer)|`0xFFF0`|
|CS selector|`0xF000`|
|CS base|`0xFFFF0000`|

### **Understanding CS:IP**

- **CS (Code Segment):** Identifies the code segment from which instructions are fetched.
    
- **IP (Instruction Pointer):** Specifies the offset of the next instruction within that segment.
    

The CPU starts in **Real Mode**, which uses segmented memory addressing.

The initial reset state is a special case: the CS base is `0xFFFF0000`, rather than the normal Real Mode calculation of `CS × 16`.

Therefore, the initial instruction address is:

```
0xFFFF0000 + 0xFFF0 = 0xFFFFFFF0
```

This is the CPU's reset vector.

## **3. Understanding x86 Real Mode**

Real Mode is the original x86 operating mode, supported for backward compatibility by modern x86 processors.

To understand why segmentation exists, we need to look at the original 8086 processor.

### **The 8086 addressing limitation**

The 8086 processor had:

- 16-bit general-purpose registers.
    
- A 20-bit address bus.
    
- A 1 MB addressable physical memory space.
    

The problem:

A 16-bit register can represent values from:

$0 \text{ to } 2^{16}-1 = 0xFFFF$

That's only 64 KB of addressable values.

However, the processor had a 20-bit address bus, allowing it to address:

$2^{20} = 1,048,576 \text{ bytes} = 1 \text{ MB}$

**The solution was memory segmentation.**

Instead of representing an entire physical address using one 16-bit register, the processor combines two values:

1. Segment selector: identifies the starting location of a segment.
    
2. Offset: identifies a location relative to that segment's starting address.
    

### **4. How Real Mode segmentation works**

In Real Mode, each segment selector is multiplied by 16 (shifted left by 4 bits) to calculate its base address.

The physical address is calculated as:

$\[ \boxed{\text{Physical Address} = (\text{Segment} \times 16) + \text{Offset}} \]$

**Visual representation**
```
          REAL MODE ADDRESS CALCULATION

          Segment Selector
             0x2000
                |
                | Multiply by 16
                | (Shift left 4 bits)
                v
          Segment Base Address
             0x20000
                |
                |
                +------------------+
                                   |
                                   v
                              Add Offset
                                0x0010
                                   |
                                   v
                         Physical Address
                             0x20010
```

### **Example 1: Calculate a physical address**

Given:

```
CS = 0x2000
IP = 0x0010
```

Apply the formula:

$\[ (0x2000 \times 16) + 0x0010 \]$

$\[ = 0x20000 + 0x0010 \]$

$\[ \boxed{0x20010} \]$

The CPU fetches the instruction from physical address `0x20010`.

### **Example 2: Maximum segment and offset**

What happens when both values are at their maximum?

```
Segment = 0xFFFF
Offset  = 0xFFFF
```

Calculate:

$\[ (0xFFFF \times 16) + 0xFFFF \]$

$\[ = 0xFFFF0 + 0xFFFF \]$

$\[ \boxed{0x10FFEF} \]$

Notice something interesting: `0x10FFEF` is beyond the original 1 MB addressable range.

In fact, it is 65,520 bytes beyond the first megabyte.

## **5. The A20 address line**

The original 8086 had a 20-bit address bus, meaning its physical addresses wrapped around after `0xFFFFF` (1 MB).

Later processors introduced the A20 address line, allowing software to access memory beyond the first megabyte.

When A20 is disabled, addresses that exceed the 20-bit range wrap around.

For example:

```
Calculated address:  0x10FFEF
A20 disabled:        0x00FFEF
```

The address effectively wraps around because the 21st address bit (A20) is unavailable.

When A20 is enabled, the processor can access the address `0x10FFEF` normally.

**Why this matters:** The Linux boot process needs to deal with this legacy x86 behavior when transitioning toward more advanced processor modes.

## **6. Key concepts to remember**

|Concept|Explanation|
|---|---|
|Real Mode|Original x86 execution mode, retained for compatibility.|
|8086|Original x86 processor with 16-bit registers and a 20-bit address bus.|
|Segmentation|Uses a segment and offset to calculate a physical address.|
|Segment base|Segment selector multiplied by 16 in Real Mode.|
|CS|Code Segment register.|
|IP|Instruction Pointer register.|
|Reset vector|Initial CPU instruction address after reset (`0xFFFFFFF0` on the processors discussed).|
|A20|Address line that enables access beyond the original 1 MB boundary.|

## **7. Mental model**

The most important thing to understand is that **the CPU does not immediately start executing the Linux kernel after power-on.**

The sequence looks like this:

```
Power button
     |
     v
Motherboard + PSU
     |
     v
Power Good signal
     |
     v
CPU reset
     |
     v
CPU enters Real Mode
     |
     v
Executes firmware instructions
     |
     v
Bootloader
     |
     v
Linux kernel
```

**The key takeaway:** Real Mode segmentation is a legacy addressing mechanism that allowed a processor with 16-bit registers to address a 1 MB physical address space. Understanding this mechanism helps explain the early stages of x86 Linux booting.
