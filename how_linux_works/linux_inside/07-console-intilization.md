# **Console Initialization in Linux x86 Boot Process**

## **1. What is a Console?**

In operating systems, a **console** is an interface used to display output from the system and, traditionally, receive input.

During early Linux kernel initialization, the kernel needs a way to display diagnostic messages before its normal console subsystem is available.

The early x86 setup code supports two output mechanisms:

|Console type|Output destination|Mechanism|
|---|---|---|
|VGA console|Monitor|BIOS video services|
|Serial console|Serial terminal|Serial port I/O|

The kernel can output characters to both destinations if serial console support has been initialized.

## **2. Console Initialization**

After copying the setup header into `boot_params.hdr`, the next step is console initialization.

The kernel calls:

```c
console_init();
```

[Implementation](https://github.com/torvalds/linux/blob/master/arch/x86/boot/early_serial_console.c)

```
arch/x86/boot/early_serial_console.c
```

The `console_init()` function looks for the `earlyprintk` option in the kernel command line.

The `earlyprintk` option tells the kernel to initialize an early serial console.

For example:

```
earlyprintk=serial,0x3f8,115200
earlyprintk=serial,ttyS0,115200
earlyprintk=ttyS0,115200
```

Breaking down the first example:

|Parameter|Meaning|
|---|---|
|`serial`|Use serial console output.|
|`0x3f8`|Serial port I/O base address (commonly COM1).|
|`115200`|Serial communication baud rate.|

**What is a baud rate?**

Baud rate describes the number of signal symbols transmitted per second. In the commonly used serial configuration, 115200 baud corresponds to 115200 bits per second.

If the kernel successfully finds and parses the `earlyprintk` option, it initializes the specified serial port.

The serial port can then be used to output early boot messages.

---
### Side note from Arduino project that might be relevant
For standard UART serial communication, one symbol represents one bit, so baud rate and bits per second (bps) are numerically equal.

### **1. For example: 9600 baud**

A typical UART frame using 8 data bits, no parity, and 1 stop bit (8N1) looks like this:

```
| Start |  D0 D1 D2 D3 D4 D5 D6 D7  | Stop |
|   0   |  0  1  0  0  0  0  0  1   |  1   |
```

That's 10 bits transmitted per byte:

- 1 start bit
    
- 8 data bits
    
- 1 stop bit
    

At 9600 baud:

$$[ T_{bit} = \frac{1}{9600} ]$$
$$[ T_{bit} \approx 104.17\ \mu s ]$$

Therefore, transmitting one complete frame takes:

$$[ 10 \times 104.17 = 1041.7\ \mu s ]$$

Approximately **1.04 milliseconds per byte**.

### **2. Compare different baud rates**

|Baud rate|Bit duration|8N1 frame duration|
|---|---|---|
|9600|104.17 μs|1.042 ms|
|19200|52.08 μs|521 μs|
|57600|17.36 μs|174 μs|
|115200|8.68 μs|86.8 μs|

### **3. Connecting this to Linux** `earlyprintk`

Remember this example from your kernel notes:

```
earlyprintk=serial,0x3f8,115200
```

The `115200` tells the serial port to communicate at 115200 baud.

Assuming standard 8N1 UART configuration:

- Each bit takes approximately 8.68 μs.
    
- Each byte takes approximately 86.8 μs to transmit.
    

This is why both communicating devices must agree on the baud rate. Otherwise, the receiver may sample the incoming bits at incorrect times and interpret the data incorrectly.

**One small technical distinction:** Baud rate technically measures symbols per second, not necessarily bits per second. They are equal in conventional UART because each symbol represents one bit.


---

## **3. Printing the First Boot Message**

After console initialization, the following code can execute:

```c
if (cmdline_find_option_bool("debug"))
    puts("early console in setup code\n");
```

Here, `cmdline_find_option_bool("debug")` checks whether the `debug` option exists in the kernel command line.

If it does, the kernel prints:

```
early console in setup code
```

Notice that the output is handled by `puts()`.

Its [implementation](https://github.com/torvalds/linux/blob/master/arch/x86/boot/tty.c) is located in:

```
arch/x86/boot/tty.c
```

### **3.1 Understanding** `puts()`

The `puts()` function prints a string character by character by repeatedly calling `putchar()`.

Conceptually:

```c
void puts(const char *str)
{
    while (*str)
        putchar(*str++);
}
```

For example:

```c
puts("Hello\n");
```

The function iterates through the string and sends each character to `putchar()`.

The newline character is also passed to `putchar()`.

## **4. Understanding** `putchar()`

Here is the implementation:

```c
void __attribute__((section(".inittext"))) putchar(int ch)
{
    if (ch == '\n')
        putchar('\r');

    bios_putchar(ch);

    if (early_serial_base != 0)
        serial_putchar(ch);
}
```

`__attribute__((section(".inittext")))` means that this code will be in `.inittext` the section. We can find it in the linker file [setup.ld](https://github.com/torvalds/linux/blob/master/arch/x86/boot/setup.ld#L19).
There are three important things happening here.

### **4.1 The newline check**

```c
if (ch == '\n')
    putchar('\r');
```

If the character is a newline (`\n`), `putchar()` first outputs a carriage return (`\r`).

Why?

Historically, terminal output distinguishes between two operations:

- `\n` (Line Feed): Moves the cursor down one line.
    
- `\r` (Carriage Return): Moves the cursor to the beginning of the current line.
    

Combining them produces the familiar behavior of moving to the beginning of the next line.

```
\r\n = Carriage Return + Line Feed
```

This is commonly used in terminal and serial communication.

### **4.2 Output through BIOS**

```c
bios_putchar(ch);
```

This sends the character to the VGA display through BIOS video services.

We will examine this implementation in the next section.

### **4.3 Output through the serial port**

```c
if (early_serial_base != 0)
    serial_putchar(ch);
```

If `early_serial_base` is nonzero, the serial port has been initialized.

The character is then sent through the serial port using `serial_putchar()`.

The implementation uses low-level port I/O instructions such as `inb` and `outb`.

**Important:** `putchar()` can send the same character to both VGA and serial output. The serial output is conditional on successful serial initialization.

## **5. Understanding** `bios_putchar()`

Let's examine how Linux outputs a character to the monitor.

```c
static void __attribute__((section(".inittext")))
bios_putchar(int ch)
{
    struct biosregs ireg;

    initregs(&ireg);

    ireg.bx = 0x0007;
    ireg.cx = 0x0001;
    ireg.ah = 0x0e;
    ireg.al = ch;

    intcall(0x10, &ireg, NULL);
}
```

The important part is:

```c
intcall(0x10, &ireg, NULL);
```

This invokes BIOS interrupt `0x10`, which provides video-related services.
[Detailed Explanation on BIOS Interrupt](#BIOS IVT Explanation)

Specifically:

```
ireg.ah = 0x0e;
ireg.al = ch;
```

These register values select the BIOS teletype output function.

|Register|Value|Purpose|
|---|---|---|
|`AH`|`0x0E`|Select BIOS teletype output function.|
|`AL`|`ch`|Character to display.|
|`BH`|`0x00`|Display page number.|
|`BL`|`0x07`|Text attribute in graphics mode.|

The BIOS teletype function displays the character and advances the cursor.

So the sequence is:

```
putchar()
    |
    v
bios_putchar()
    |
    v
Prepare BIOS registers
    |
    v
intcall(0x10, ...)
    |
    v
BIOS video interrupt
    |
    v
Character displayed on monitor
```

### **5.1 What is** `initregs()`**?**

Before invoking the BIOS interrupt, the code prepares a `biosregs` structure.

```c
initregs(&ireg);
```

Its implementation initializes the structure using `memset()`:

```c
memset(reg, 0, sizeof(*reg));

reg->eflags |= X86_EFLAGS_CF;
reg->ds = ds();
reg->es = ds();
reg->fs = fs();
reg->gs = gs();
```

Let's understand each operation.

**Step 1: Initialize everything to zero**

```c
memset(reg, 0, sizeof(*reg));
```

This clears the entire `biosregs` structure.

**Step 2: Set the Carry Flag**

```c
reg->eflags |= X86_EFLAGS_CF;
```

This sets the Carry Flag in the saved flags register.

**Step 3: Initialize segment registers**

```c
reg->ds = ds();
reg->es = ds();
reg->fs = fs();
reg->gs = gs();
```

These operations populate the corresponding segment-register fields with the current segment-register values.

The resulting structure contains the register state needed by the BIOS interrupt wrapper.

## **6. Understanding the Assembly Implementation of** `memset()`

Just like the earlier `memcpy()` [implementation](https://github.com/torvalds/linux/blob/master/arch/x86/boot/copy.S#L36), Linux provides its own assembly implementation of `memset()`.

Location:

```
arch/x86/boot/copy.S
```

Implementation:

```assembly
GLOBAL(memset)
    pushw   %di
    movw    %ax, %di
    movzbl  %dl, %eax
    imull   $0x01010101, %eax
    pushw   %cx
    shrw    $2, %cx
    rep; stosl
    popw    %cx
    andw    $3, %cx
    rep; stosb
    popw    %di
    retl
ENDPROC(memset)
```

### **6.1 What does** `memset()` **do?**

Unlike `memcpy()`, which copies bytes from one memory location to another, `memset()` fills a memory region with the same byte value.

Example:

```c
int values[4];

memset(values, 7, sizeof(values));
```

The resulting memory representation looks like:

```
07 07 07 07 07 07 07 07
07 07 07 07 07 07 07 07
```

Every byte is filled with `0x07`.

**Important:** `memset()` operates on individual bytes, not individual integers.

### **6.2 Calling convention**

The early boot implementation uses the same register-based calling convention as `memcpy()`.

For:

```c
memset(reg, 0, sizeof(*reg));
```

The arguments are passed as follows:

|Register|Argument|Purpose|
|---|---|---|
|`AX`|`reg`|Destination address|
|`DX`|`0`|Byte value to fill|
|`CX`|`sizeof(*reg)`|Number of bytes to fill|

### **6.3 Step-by-step assembly walkthrough**

**Step 1: Preserve the destination index register**

```
pushw %di
```

Save the original `DI` value because the function will modify it.

**Step 2: Set the destination address**

```
movw %ax, %di
```

`DI` now contains the destination address.

```
DI = reg
```

**Step 3: Prepare the byte value**

```
movzbl %dl, %eax
```

`MOVZBL` means Move with Zero Extension from an 8-bit source to a 32-bit destination.

It copies the byte in `DL` into `EAX` and fills the remaining upper bits with zeros.

For example:

```
DL  = 0x07

EAX = 0x00000007
```

**Step 4: Replicate the byte across EAX**

```
imull $0x01010101, %eax
```

This multiplies `EAX` by `0x01010101`.

Why?

Because the next operation will write 4 bytes at a time.

Suppose we want to fill memory with `0x07`.

Initially:

```
EAX = 0x00000007
```

After multiplication:

```
EAX = 0x07070707
```

Now all four bytes contain the desired value.

This is a clever optimization: instead of writing one byte at a time, the function can write four identical bytes in one operation.

**Step 5: Preserve the original size**

```
pushw %cx
```

Save the original number of bytes because `CX` will be modified.

**Step 6: Calculate the number of complete 4-byte units**

```
shrw $2, %cx
```

This divides the byte count by four.

For example:

```
Original size = 22 bytes

22 >> 2 = 5
```

We can write five complete 4-byte units.

**Step 7: Fill memory with 4-byte values**

```
rep; stosl
```

`STOSL` stores the 4-byte value in `EAX` into the memory location pointed to by `ES:DI`.

After each operation:

- `DI` advances by 4 bytes.
    
- `CX` decreases by 1.
    

`REP` repeats the instruction until `CX` reaches zero.

For example:

```
EAX = 0x07070707

Write 4 bytes
Write 4 bytes
Write 4 bytes
Write 4 bytes
Write 4 bytes

Total = 20 bytes
```

**Step 8: Restore the original size**

```
popw %cx
```

Restore the original byte count.

**Step 9: Calculate remaining bytes**

```
andw $3, %cx
```

This calculates the remainder after division by four.

Equivalent to:

```
remaining_bytes = original_size % 4;
```

For example:

```
22 % 4 = 2
```

**Step 10: Fill the remaining bytes**

```
rep; stosb
```

`STOSB` stores one byte from `AL` into the memory location pointed to by `ES:DI`.

The `REP` prefix repeats this operation for the remaining bytes.

**Step 11: Restore DI and return**

```
popw %di
retl
```

Restore the original `DI` register and return to the caller.

### **6.4 Visualizing the** `memset()` **operation**

Suppose we execute:

```c
memset(reg, 0x07, 22);
```

The assembly implementation fills memory as follows:

```
Destination memory:

┌─────────────────────────────────────────────────────┐
│ 07 07 07 07 │ 07 07 07 07 │ 07 07 07 07 │           │
│ 07 07 07 07 │ 07 07 07 07 │ 07 07                   │
└─────────────────────────────────────────────────────┘

       20 bytes                  2 bytes
       STOSL                     STOSB
       (5 × 4)                   (2 × 1)
```

The final result is 22 bytes, all containing `0x07`.

## **7. Understanding** `.inittext`

You might have noticed this attribute in several functions:

```
__attribute__((section(".inittext")))
```

For example:

```
void __attribute__((section(".inittext"))) putchar(int ch)
```

This is a GCC compiler attribute that instructs the compiler to place the function in a specific section named `.inittext`.

The linker script determines where this section is placed in the final kernel setup binary.

You can find the relevant linker script here:

```
arch/x86/boot/setup.ld
```

Why does Linux do this?

These functions are needed during early initialization. Once initialization is complete, their memory can potentially be reclaimed instead of remaining allocated permanently.

This is part of the broader Linux kernel initialization-memory mechanism.

## **8. Putting Everything Together**

Let's connect the entire sequence.

```

Kernel setup
    |
    v
copy_boot_params()
    |
    v
Copy setup_header into boot_params.hdr
    |
    v
console_init()
    |
    v
Search command line for earlyprintk
    |
    +---- Found ----------------> Initialize serial port
    |                                  |
    |                                  v
    |                           early_serial_base != 0
    |
    v
Check for debug option
    |
    v
puts("early console in setup code\n")
    |
    v
putchar()
    |
    +-------------------------+
    |                         |
    v                         v
bios_putchar()          serial_putchar()
    |                         |
    v                         v
BIOS interrupt 0x10      Serial port I/O
    |                         |
    v                         v
Monitor (VGA)            Serial terminal
```

## **9. Important Functions and Source Files**

|Function / Component|Source file|Purpose|
|---|---|---|
|`console_init()`|`early_serial_console.c`|Initializes early serial console.|
|`puts()`|`tty.c`|Prints a string character by character.|
|`putchar()`|`tty.c`|Outputs an individual character.|
|`bios_putchar()`|`tty.c`|Outputs a character through BIOS video services.|
|`serial_putchar()`|`early_serial_console.c`|Outputs a character through the serial port.|
|`initregs()`|`bioscall.S` / related setup code|Initializes the BIOS register structure.|
|`memset()`|`copy.S`|Fills a memory region with a byte value.|
|`memcpy()`|`copy.S`|Copies memory from one location to another.|

_Note: Source locations and implementation details can vary between Linux kernel versions._

## **10. Key Takeaways**

1. A console is an output interface. In this early boot implementation, output can go to the monitor or a serial terminal.
    
2. `console_init()` searches for the `earlyprintk` command-line option and initializes the serial port when requested.
    
3. `puts()` prints strings by repeatedly calling `putchar()`.
    
4. `putchar()` sends characters to the BIOS VGA output and, if initialized, the serial port.
    
5. BIOS interrupt `0x10`, with `AH = 0x0E`, provides teletype character output.
    
6. `memset()` fills memory with a repeated byte value, whereas `memcpy()` copies bytes from another memory location.
    
7. `.inittext` identifies code intended for early initialization.
    

## **11. Things Worth Remembering**

|Concept|Remember|
|---|---|
|`\n`|Line Feed|
|`\r`|Carriage Return|
|`int 0x10`|BIOS video services|
|`AH = 0x0E`|BIOS teletype output|
|`AL`|Character to display|
|`STOSL`|Store 4 bytes from EAX into memory|
|`STOSB`|Store 1 byte from AL into memory|
|`REP`|Repeat a string instruction|
|`.inittext`|Section containing early initialization code|

**A useful next step:** When reading the actual source, follow `putchar()` → `bios_putchar()` → `intcall()`. This will help you understand how Linux transitions from ordinary C code into BIOS interrupt-based operations during early boot.


---
# BIOS IVT Explanation

At this point in time the bios interrupt table is still there ? is that why it is still able to call the bios with ?

```
intcall(0x10, &ireg, NULL);
```


Exactly! That's the reason. **At this stage of Linux x86 boot, the BIOS is still available, so the kernel can invoke BIOS services using interrupts such as** `INT 0x10`**.**

There are a few important details to understand.

## **1. The BIOS Interrupt Vector Table (IVT)**

In traditional x86 real mode, the processor uses the **Interrupt Vector Table (IVT)** to locate interrupt handlers.

The IVT is located at the beginning of physical memory:

```
Physical address: 0x00000000

┌──────────────────────────────┐
│ Interrupt Vector Table (IVT) │
│                              │
│ Entry 0: INT 0x00            │
│ Entry 1: INT 0x01            │
│ ...                          │
│ Entry 16: INT 0x10           │
│ ...                          │
│ Entry 255: INT 0xFF          │
└──────────────────────────────┘
```

Each IVT entry is 4 bytes:

- 2 bytes: Offset of the interrupt handler.
    
- 2 bytes: Segment of the interrupt handler.
    

There are 256 entries, occupying 1024 bytes (1 KB).

## **2. What happens when Linux calls** `intcall(0x10, ...)`**?**

Your code:

```c
intcall(0x10, &ireg, NULL);
```

Eventually invokes the x86 software interrupt instruction:

```
int $0x10
```

Conceptually, the sequence is:

1. The CPU receives the software interrupt.
    
2. It looks up entry `0x10` in the IVT.
    
3. The IVT provides the segment:offset address of the BIOS interrupt handler.
    
4. The CPU transfers execution to that handler.
    
5. The BIOS handles the requested video operation.
    
6. Execution eventually returns to the calling code.
    

For your particular example:

```
ireg.ah = 0x0e;
ireg.al = ch;
```

The BIOS interprets this as a teletype output request and displays the character.

## **3. Why can Linux still use the BIOS?**

Because Linux is still executing its early boot setup code.

At this point, the processor is operating in the BIOS-compatible real-mode environment (or the setup code's real-mode execution environment).

Linux hasn't yet transitioned into its normal protected-mode or long-mode kernel execution environment.

This means BIOS services are still accessible.

The important distinction:

|Boot stage|BIOS interrupts|
|---|---|
|BIOS bootloader execution|Available|
|Linux early setup (real mode)|Available|
|Protected-mode kernel execution|Generally unavailable|
|Long-mode kernel execution|Generally unavailable|

Once Linux transitions into protected mode, it cannot simply invoke BIOS real-mode interrupt handlers using `INT 0x10`.

## **4. Why does Linux eventually stop using BIOS?**

BIOS services were designed for the boot environment, not for a fully operational multitasking operating system.

Linux eventually takes control of hardware and manages its own:

- Memory management.
    
- Interrupt handling.
    
- Device drivers.
    
- Display output.
    
- Serial communication.
    

It no longer depends on BIOS routines for normal operation.

## **5. The important connection**

Think about the sequence you're currently studying:

```
BIOS initializes hardware
        |
        v
Bootloader loads Linux
        |
        v
Linux early setup (real mode)
        |
        |  BIOS services still available
        |
        v
console_init()
        |
        v
putchar()
        |
        v
bios_putchar()
        |
        v
INT 0x10
        |
        v
BIOS displays character
        |
        v
Linux transitions to protected mode
        |
        v
Linux takes control of hardware
```

**One detail to remember:** The IVT is not the same as the IDT (Interrupt Descriptor Table).

- **IVT:** Used for interrupt handling in real mode.
    
- **IDT:** Used for interrupt handling in protected mode and long mode.
    

This distinction will become particularly important when you start studying how Linux initializes its own interrupt handling.

You're essentially looking at the last stages where Linux can conveniently use BIOS functionality before taking over the machine.