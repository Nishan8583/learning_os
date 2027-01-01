# **Linux Kernel Boot Process – Heap Initialization, CPU Validation, Memory Detection, and BIOS Queries**

## **1. Heap Initialization**

After preparing the **stack** and **BSS section** in `header.S`, the kernel initializes its heap using the `init_heap()` function [here](https://github.com/torvalds/linux/blob/4282ca8931bb8199f569bb2bb46752b22b6b31f4/arch/x86/boot/main.c#L118).

The heap is required for dynamic memory allocation during the kernel setup process.

### **1.1 Checking whether the heap can be used**

The first step is checking the `CAN_USE_HEAP` flag in the kernel setup header's `loadflags` field.

```c
char *stack_end;

if (boot_params.hdr.loadflags & CAN_USE_HEAP) {
    asm("leal %P1(%%esp),%0"
        : "=r" (stack_end) : "i" (-STACK_SIZE));
}
```

The inline assembly calculates the end of the available stack space:

```c
stack_end = esp - STACK_SIZE;
```

**Important:**

- `ESP` points to the current stack position.
    
- `STACK_SIZE` represents the amount of memory reserved for the stack.
    
- Subtracting `STACK_SIZE` calculates the lower boundary of the reserved stack region.
    

### **1.2 Calculating the heap boundary**

Next, the kernel calculates the end of the heap:

```c
heap_end = (char *)((size_t)boot_params.hdr.heap_end_ptr + 0x200);
```

This calculation adds `0x200` (512 bytes) to `heap_end_ptr`.

Conceptually:

```c
heap_end = heap_end_ptr + 512;
```

### **1.3 Preventing heap and stack overlap**

The kernel checks whether the calculated heap boundary exceeds the available stack boundary.

If `heap_end` is greater than `stack_end`, it adjusts `stack_end` to match `heap_end`.

This ensures that the heap does not extend into the reserved stack region.

After initialization, the kernel can use the heap through the `GET_HEAP` mechanism.

The actual heap allocation mechanism is covered in a later part of the kernel setup process.

## **2. CPU Validation**

After heap initialization, the kernel validates whether the current processor supports the features required to boot the kernel.

The main function responsible for this is:

```c
validate_cpu()
```

**Source:** `arch/x86/boot/cpu.c` [link](https://github.com/torvalds/linux/blob/master/arch/x86/boot/cpu.c)

### **2.1 Calling check_cpu()**

`validate_cpu()` calls `check_cpu()` and passes three arguments:

```c
check_cpu(&cpu_level, &req_level, &err_flags);
```

|Argument|Description|
|---|---|
|`cpu_level`|CPU capability level detected by the kernel.|
|`req_level`|Minimum CPU level required by the kernel.|
|`err_flags`|Flags describing CPU-related errors or missing capabilities.|

The kernel then compares the detected CPU level against the required CPU level:

```c
if (cpu_level < req_level) {
    ...
    return -1;
}
```

If the CPU does not meet the minimum requirements, validation fails.

### **2.2 What does check_cpu() validate?**

The `check_cpu()` function performs several checks:

- **CPU feature flags:** Checks which processor features are supported.
    
- **Long mode:** For x86-64 kernels, checks whether the processor supports 64-bit long mode.
    
- **CPU vendor:** Identifies the processor manufacturer.
    
- **Vendor-specific preparation:** Handles processor-specific requirements.
    

For example, on certain AMD processors, the kernel checks whether SSE and SSE2 are available and handles missing support appropriately.

**Key takeaway:** CPU validation ensures that the processor can execute the kernel before the boot process continues.

## **3. Memory Detection**

The next step is detecting the available physical memory.

The kernel uses the `detect_memory()` function to obtain a map describing the system's physical memory layout.

It supports multiple BIOS interfaces:

|BIOS interface|Description|
|---|---|
|`0xE820`|Returns a memory map containing physical memory regions and their types.|
|`0xE801`|Legacy BIOS interface for detecting extended memory.|
|`0x88`|Older BIOS interface for detecting extended memory.|

This section focuses on the **E820 memory detection interface**.

### **3.1 E820 memory detection**

The implementation is located in [here](https://github.com/torvalds/linux/blob/master/arch/x86/boot/memory.c):

```
arch/x86/boot/memory.c
```

The relevant function is:

```
detect_memory_e820()
```

It uses the BIOS interrupt `0x15` with function number `0xE820` to retrieve information about physical memory.

### **3.2 Preparing BIOS registers**

Before invoking the BIOS interrupt, the kernel initializes the BIOS register structure.

```c
initregs(&ireg);

ireg.ax  = 0xe820;
ireg.cx  = sizeof buf;
ireg.edx = SMAP;
ireg.di  = (size_t)&buf;
```

The registers must contain specific values:

|Register|Value|Purpose|
|---|---|---|
|`EAX`|`0xE820`|Selects the E820 BIOS function.|
|`ECX`|`sizeof buf`|Specifies the size of the memory information buffer.|
|`EDX`|`SMAP`|Contains the required SMAP signature.|
|`ES:DI`|Buffer address|Points to the buffer where BIOS writes memory information.|
|`EBX`|`0` initially|Starts the memory map enumeration.|

**SMAP** stands for System Memory Map.

### **3.3 Retrieving memory map entries**

The kernel invokes BIOS interrupt `0x15`:

```c
intcall(0x15, &ireg, &oreg);
```

The BIOS writes a memory map entry into the supplied buffer.

Each entry describes a physical memory region.

To retrieve the next entry, the kernel calls the interrupt again.

However, it must first copy the returned `EBX` value into the input register structure:

```c
ireg.ebx = oreg.ebx;
```

`EBX` acts as a continuation token that allows the BIOS to return the next memory map entry.

The kernel repeats this process in a loop until all entries have been retrieved.

### **3.4 E820 memory map entries**

Each memory map entry contains three important pieces of information:

|Field|Description|
|---|---|
|Starting address|Physical address where the memory region begins.|
|Size|Length of the memory region in bytes.|
|Type|Describes how the memory region can be used.|

Common memory region types include:

- **Usable RAM:** Memory available for general system use.
    
- **Reserved:** Memory reserved for firmware or hardware.
    
- **ACPI-related memory:** Memory used for ACPI information.
    
- **Unusable memory:** Memory that should not be used by the operating system.
    

The collected entries are stored in an array of `e820entry` structures.

### **3.5 Viewing the E820 memory map**

You can see the detected memory map in Linux kernel logs using:

```
dmesg | grep -i e820
```

Example output:

```
[ 0.000000] e820: BIOS-provided physical RAM map:

[ 0.000000] BIOS-e820:
[mem 0x0000000000000000-0x000000000009fbff] usable

[ 0.000000] BIOS-e820:
[mem 0x000000000009fc00-0x000000000009ffff] reserved

[ 0.000000] BIOS-e820:
[mem 0x00000000000f0000-0x00000000000fffff] reserved

[ 0.000000] BIOS-e820:
[mem 0x0000000000100000-0x000000003ffdffff] usable

[ 0.000000] BIOS-e820:
[mem 0x000000003ffe0000-0x000000003fffffff] reserved
```

For example:

```
[mem 0x0000000000100000-0x000000003ffdffff] usable
```

This tells us that the physical memory region between those addresses is available for general use.

**Key takeaway:** E820 provides the kernel with a map of physical memory, allowing it to distinguish usable RAM from memory reserved for other purposes.

## **4. Keyboard Initialization**

The kernel next initializes the keyboard using:

```c
keyboard_init()
```

This function uses BIOS interrupt `0x16`, which provides keyboard-related services.

### **4.1 Retrieving keyboard status**

First, the kernel initializes the BIOS registers and sets `AH` to `0x02`.

```c
initregs(&ireg);

ireg.ah = 0x02; /* Get keyboard status */

intcall(0x16, &ireg, &oreg);

boot_params.kbd_status = oreg.al;
```

BIOS interrupt `0x16`, function `0x02`, retrieves the keyboard status flags.

The returned value in `AL` is stored in:

```
boot_params.kbd_status
```

These status flags provide information about the keyboard state, such as:

- Right Shift pressed.
    
- Left Shift pressed.
    
- Ctrl pressed.
    
- Alt pressed.
    
- Scroll Lock enabled.
    
- Num Lock enabled.
    
- Caps Lock enabled.
    

### **4.2 Configuring keyboard repeat rate**

After retrieving the keyboard status, the kernel configures the keyboard repeat rate and delay.

```c
ireg.ax = 0x0305; /* Set keyboard repeat rate */

intcall(0x16, &ireg, NULL);
```

Here:

- `AH = 0x03` selects the BIOS function for setting typematic rate and delay.
    
- `AL = 0x05` specifies the requested repeat-rate and delay settings.
    

**Key takeaway:** The kernel retrieves the initial keyboard state and configures keyboard behavior before continuing the setup process.

## **5. Hardware and BIOS Information Queries**

The kernel performs several additional queries to retrieve hardware and firmware information.

These queries help the kernel identify available hardware capabilities and BIOS-supported functionality.

The main functions covered here are:

1. `query_mca()`
    
2. `query_ist()`
    
3. `query_apm_bios()`
    
4. `query_edd()`
    

### **5.1 Machine Check Architecture / MCA query**

The `query_mca()` function queries BIOS system information.

It uses BIOS interrupt `0x15` with:

```
AH = 0xC0
```

Example implementation:

```c
int query_mca(void)
{
    struct biosregs ireg, oreg;
    u16 len;

    initregs(&ireg);

    ireg.ah = 0xc0;

    intcall(0x15, &ireg, &oreg);

    if (oreg.eflags & X86_EFLAGS_CF)
        return -1; /* No MCA present */

    set_fs(oreg.es);

    len = rdfs16(oreg.bx);

    if (len > sizeof(boot_params.sys_desc_table))
        len = sizeof(boot_params.sys_desc_table);

    copy_from_fs(&boot_params.sys_desc_table, oreg.bx, len);

    return 0;
}
```

#### **Understanding the implementation**

**Step 1: Initialize the BIOS registers**

```c
initregs(&ireg);
ireg.ah = 0xc0;
```

The `AH` register is set to `0xC0`, selecting the BIOS system configuration parameter function.

**Step 2: Execute BIOS interrupt**

```c
intcall(0x15, &ireg, &oreg);
```

The BIOS interrupt returns system information.

**Step 3: Check the Carry Flag**

```c
if (oreg.eflags & X86_EFLAGS_CF)
    return -1;
```

The Carry Flag indicates whether the BIOS call succeeded.

- `CF = 0`: The BIOS call succeeded.
    
- `CF = 1`: The BIOS call failed or the requested information is unavailable.
    

**Step 4: Retrieve the system information table**

If the call succeeds, the BIOS returns a pointer to the system information table in:

```
ES:BX
```

The kernel sets the `FS` segment register to the returned `ES` value:

```
set_fs(oreg.es);
```

It then retrieves the table length:

```
len = rdfs16(oreg.bx);
```

Finally, it copies the table into:

```
boot_params.sys_desc_table
```

#### **Understanding set_fs()**

The implementation of `set_fs()` is relatively simple:

```c
static inline void set_fs(u16 seg)
{
    asm volatile("movw %0,%%fs" : : "rm" (seg));
}
```

This inline assembly moves the supplied segment value into the CPU's `FS` segment register.

The kernel uses similar helper functions for accessing segment registers:

- `set_fs()` – Sets the FS register.
    
- `set_gs()` – Sets the GS register.
    
- `fs()` – Reads the FS register.
    
- `gs()` – Reads the GS register.
    

#### **System information table structure**

The BIOS system information table contains hardware and firmware-related information.

|Offset|Size|Description|
|---|---|---|
|`00h`|WORD|Number of bytes following this field.|
|`02h`|BYTE|Machine model.|
|`03h`|BYTE|Machine submodel.|
|`04h`|BYTE|BIOS revision.|
|`05h`|BYTE|Feature byte 1.|
|`06h`|BYTE|Feature byte 2.|
|`07h`|BYTE|Feature byte 3.|
|`08h`|BYTE|Feature byte 4.|
|`09h`|BYTE|Feature byte 5.|

Additional fields may contain vendor-specific information.

For example:

- AWARD BIOS: Copyright notice.
    
- Phoenix BIOS: BIOS version information and vendor signature.
    
- Toshiba: Vendor-specific identification information.
    

### **5.2 Intel SpeedStep Information**

The next function is:

```c
query_ist()
```

IST stands for **Intel SpeedStep Technology**.

This function queries BIOS information related to Intel SpeedStep.

The general process is:

1. Check whether the CPU level supports the required functionality.
    
2. If supported, invoke BIOS interrupt `0x15`.
    
3. Retrieve the relevant information.
    
4. Store the returned information in `boot_params`.
    

SpeedStep is a processor power-management technology that allows supported processors to adjust operating frequency and voltage.

### **5.3 Advanced Power Management (APM) Query**

The next function is:

```c
query_apm_bios()
```

APM stands for **Advanced Power Management**.

It retrieves power-management information provided by the BIOS.

This function uses BIOS interrupt `0x15`.

#### **Step 1: Check whether APM is supported**

The function initially calls BIOS interrupt `0x15` with:

```
AH = 0x53
```

It checks several returned values:

|Register / Flag|Expected value|Purpose|
|---|---|---|
|`BX`|`0x504D`|APM signature (`PM`).|
|Carry Flag|`0`|Indicates successful BIOS call.|
|`CX`|`0x02`|Indicates protected-mode interface support.|

If these conditions are satisfied, the BIOS supports the required APM functionality.

#### **Step 2: Disconnect the existing APM interface**

The kernel then invokes BIOS interrupt `0x15` again with:

```
AX = 0x5304
```

This requests disconnection of the existing APM interface.

The kernel can then connect to the 32-bit protected-mode interface.

#### **Step 3: Store APM information**

The information returned by the BIOS is stored in:

```
boot_params.apm_bios_info
```

#### **When is query_apm_bios() executed?**

This function is conditional on the kernel configuration:

```
#if defined(CONFIG_APM) || defined(CONFIG_APM_MODULE)
    query_apm_bios();
#endif
```

It only executes when either `CONFIG_APM` or `CONFIG_APM_MODULE` is enabled.

**Key takeaway:** APM allows the kernel to retrieve legacy BIOS power-management capabilities. It is largely superseded by ACPI on modern systems.

### **5.4 Enhanced Disk Drive (EDD) Query**

The final query is:

```
query_edd()
```

EDD stands for **Enhanced Disk Drive**.

It retrieves information about BIOS-supported storage devices.

This is useful during early boot because the kernel can obtain information about disk devices before fully initializing its own storage drivers.

#### **Step 1: Check the kernel command-line option**

The function first checks the `edd` option passed through the kernel command line.

If EDD is disabled:

```
edd=off
```

The function returns without querying the BIOS.

#### **Step 2: Iterate over BIOS-supported hard drives**

If EDD is enabled, the kernel iterates through BIOS disk device numbers:

```c
for (devno = 0x80;
     devno < 0x80 + EDD_MBR_SIG_MAX;
     devno++) {

    if (!get_edd_info(devno, &ei) &&
        boot_params.eddbuf_entries < EDDMAXNR) {

        memcpy(edp, &ei, sizeof ei);

        edp++;

        boot_params.eddbuf_entries++;
    }
}
```

Important values:

|Value|Description|
|---|---|
|`0x80`|First BIOS hard disk device number.|
|`EDD_MBR_SIG_MAX`|Maximum number of BIOS disk numbers to examine (16).|
|`EDDMAXNR`|Maximum number of EDD information entries stored.|
|`devno`|Current BIOS disk device number.|
|`ei`|Structure containing retrieved EDD information.|

The loop checks BIOS disk numbers from `0x80` through `0x8F`.

For each device, it attempts to retrieve EDD information.

If successful, the information is copied into the EDD information array and the entry counter is incremented.

#### **Step 3: Understanding get_edd_info()**

The `get_edd_info()` function performs the actual BIOS queries.

It uses BIOS interrupt `0x13`, which provides disk-related services.

**First BIOS call: Check EDD support**

```
AH = 0x41
```

The function checks whether the disk BIOS supports the Enhanced Disk Drive extensions.

**Second BIOS call: Retrieve EDD information**

```
AH = 0x48
```

If EDD is supported, the function invokes the interrupt again.

The `SI` register contains the address of the buffer where the BIOS should write the EDD information.

The returned information is then stored in an `edd_info` structure.

## **6. Boot Setup Sequence Summary**

The following diagram summarizes the operations covered in this section.
```mermaid
flowchart TD
    A["Stack and BSS prepared"] --> B["Initialize heap"]
    B --> C["Validate CPU"]
    C --> D["Detect physical memory"]
    D --> E["Initialize keyboard"]
    E --> F["Query hardware and BIOS information"]

    F --> G["query_mca"]
    F --> H["query_ist"]
    F --> I["query_apm_bios"]
    F --> J["query_edd"]

    G --> K["Continue kernel setup"]
    H --> K
    I --> K
    J --> K
```


### **Important BIOS Interrupts Reference**

|Interrupt|Function|Purpose|
|---|---|---|
|`0x15`|`0xE820`|Retrieve physical memory map.|
|`0x15`|`0xC0`|Retrieve system configuration information.|
|`0x15`|`0x53`|Check APM installation.|
|`0x15`|`0x5304`|Disconnect APM interface.|
|`0x16`|`0x02`|Retrieve keyboard status.|
|`0x16`|`0x03`|Configure keyboard repeat rate and delay.|
|`0x13`|`0x41`|Check EDD support.|
|`0x13`|`0x48`|Retrieve EDD drive parameters.|

## **7. Key Concepts to Remember**

|Concept|What to remember|
|---|---|
|Heap initialization|Establishes the available heap boundary while protecting the stack.|
|CPU validation|Checks whether the processor meets the kernel's minimum requirements.|
|E820|BIOS interface used to retrieve the physical memory map.|
|SMAP|Signature required for the E820 BIOS call.|
|EBX continuation value|Allows successive E820 calls to retrieve additional memory entries.|
|BIOS interrupt `0x16`|Provides keyboard services.|
|FS segment register|Used by the early boot code to access the BIOS system information table.|
|MCA query|Retrieves BIOS system configuration information.|
|IST query|Retrieves Intel SpeedStep information.|
|APM|Legacy BIOS power-management interface.|
|EDD|BIOS interface for retrieving enhanced disk information.|

**Overall understanding:** At this stage, the kernel is still executing its early boot setup code. It is preparing memory allocation, validating the processor, discovering physical memory, initializing basic input functionality, and collecting firmware-provided hardware information before proceeding with the rest of kernel initialization.
