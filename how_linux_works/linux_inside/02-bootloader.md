#   Linux Boot Process – Bootloader (GRUB 2)

This section covers what happens after BIOS transfers control to the boot sector and how GRUB 2 loads the Linux kernel into memory.

The important distinction is that **GRUB is responsible for preparing the Linux kernel for execution.** It loads the kernel, provides boot information, fills required header fields, and transfers control to the kernel's entry point.

## **1. What is a Bootloader?**

A bootloader is a program responsible for loading an operating system kernel into memory and transferring execution to it.

Examples of Linux bootloaders:

- **GRUB 2** – Grand Unified Bootloader.
    
- **Syslinux** – A bootloader commonly used for Linux and other operating systems.
    

The Linux kernel defines a **Boot Protocol** that specifies the requirements a bootloader must satisfy to boot Linux.

This protocol defines things such as:

- How the kernel should be loaded into memory.
    
- Which kernel header fields the bootloader must populate.
    
- How boot parameters are passed.
    
- Where the bootloader should transfer execution.
    

This section uses GRUB 2 as its example.

## **2. GRUB 2 Boot Process**

After BIOS selects a bootable device, it transfers execution to the boot sector code.

For a traditional BIOS-based GRUB installation, the process starts with `boot.img`.

### **GRUB 2 components**

GRUB 2 uses multiple stages because the initial boot sector has very limited space.

**Stage 1:** `boot.img`

- Located in the first sector of the boot device.
    
- Very small because the boot sector has limited space.
    
- Contains a pointer used to locate the next part of GRUB.
    
- Its primary responsibility is to load the next component.
    

**Stage 2:** `diskboot.img`

- Usually stored immediately after the first sector, in the unused space before the first partition.
    
- Loads the remaining GRUB core image into memory.
    

**Stage 3: GRUB core image**

The core image contains:

- GRUB's core functionality.
    
- Drivers needed to access filesystems.
    
- Filesystem support.
    
- Additional modules required to continue booting.
    

Once the core image has been loaded, GRUB executes `grub_main`.

### **Bootloader execution flow**

```
                  BIOS
                   |
                   v
          Selects boot device
                   |
                   v
           Loads boot sector
                   |
                   v
                boot.img
                   |
                   v
              diskboot.img
                   |
                   v
           Loads GRUB core image
                   |
                   v
               grub_main
                   |
                   v
        Initialize GRUB environment
                   |
                   v
        Load and parse grub.cfg
                   |
                   v
             Normal mode
                   |
                   v
            GRUB boot menu
                   |
                   v
         User selects OS entry
                   |
                   v
       grub_menu_execute_entry
                   |
                   v
             grub boot command
                   |
                   v
           Load Linux kernel
```

_Note: This describes the traditional BIOS-based GRUB 2 boot path discussed in the source. Modern UEFI installations use a different initial loading path._

## **3. What Happens Inside grub_main?**

After the GRUB core image is loaded, execution reaches:

```c
grub_main();
```

This function initializes the GRUB environment.

Its responsibilities include:

1. Initializing the console.
    
2. Determining the base address for GRUB modules.
    
3. Setting the root device.
    
4. Loading and parsing the GRUB configuration file.
    
5. Loading required modules.
    
6. Transitioning GRUB into normal mode.
    

### **What is normal mode?**

Normal mode provides the functionality needed to interact with the GRUB configuration and boot operating systems.

The function:

```c
grub_normal_execute();
```

(from `grub-core/normal/main.c` in the source discussed) completes the remaining preparation and displays the GRUB menu.

For example:

```c
+--------------------------------------+
|             GNU GRUB                 |
+--------------------------------------+
|                                      |
|  * Ubuntu                            |
|    Advanced options for Ubuntu       |
|    Windows Boot Manager              |
|                                      |
+--------------------------------------+
```

The actual entries depend on the system configuration.

### **What happens when you select an entry?**

GRUB executes:

```c
grub_menu_execute_entry();
```

This runs the selected menu entry.

The entry eventually invokes GRUB's `boot` command, which initiates the booting of the selected operating system.

For Linux, this means loading the kernel and preparing the information required by the Linux Boot Protocol.

## **4. Linux Kernel Boot Protocol**

Now we reach an important distinction:

GRUB doesn't simply load the Linux kernel into memory and jump to an arbitrary address.

The Linux kernel defines a boot protocol that tells bootloaders exactly how to prepare and start it.

One important part of this protocol is the **kernel setup header**.

### **Kernel setup header**

The kernel setup header contains fields describing how the kernel should be booted.

The bootloader must populate the fields marked as writable by the Linux Boot Protocol.

These values may come from:

- The bootloader configuration.
    
- Kernel command-line parameters.
    
- Values calculated by the bootloader.
    

The setup header begins at offset `0x01F1` from the kernel setup code, as described in the article.

The source file:

`arch/x86/boot/header.S`

contains the header definition.

Example:

```asm
.globl hdr
hdr:

setup_sects: .byte 0
root_flags:  .word ROOT_RDONLY
syssize:     .long 0
ram_size:    .word 0
vid_mode:    .word SVGA_MODE
root_dev:    .word 0
boot_flag:   .word 0xAA55
```

### **Understanding some header fields**

| Field         | Purpose                                         |
| ------------- | ----------------------------------------------- |
| `setup_sects` | Number of setup sectors in the kernel image.    |
| `root_flags`  | Root filesystem-related flags.                  |
| `syssize`     | Size information for the protected-mode kernel. |
| `ram_size`    | Legacy RAM size field.                          |
| `vid_mode`    | Requested video mode.                           |
| `root_dev`    | Root device information.                        |
| `boot_flag`   | Boot signature (`0xAA55`).                      |

**Important:** The values shown in the assembly source are initial definitions. The bootloader must populate the relevant writable fields according to the boot protocol.

Not every field is necessarily written by GRUB.

## **5. Kernel Memory Layout After Loading**

Once GRUB loads the Linux kernel, memory must be arranged according to the Linux Boot Protocol.

The kernel needs different regions for different purposes:

- Kernel setup code.
    
- Stack and heap for real-mode setup.
    
- Kernel command line.
    
- Protected-mode kernel.
    
- BIOS-reserved memory.
    

The following is the memory layout described in the article.

### **Memory layout diagram**

```
              KERNEL MEMORY LAYOUT

0x100000  +--------------------------------+
          |                                |
          |       Protected-mode           |
          |          Kernel                |
          |                                |
0x0A0000  +--------------------------------+
          |                                |
          |        I/O Memory Hole         |
          |                                |
          +--------------------------------+
          |                                |
          |       Reserved for BIOS        |
          |                                |
          |          (Leave unused         |
          |        as much as possible)    |
          |                                |
          +--------------------------------+
          |                                |
          |        Command Line            |
          |                                |
          |        Can also be below       |
          |        X + 0x10000             |
          |                                |
X+0x10000 +--------------------------------+
          |                                |
          |          Stack / Heap          |
          |                                |
          |      Used by kernel's          |
          |       real-mode code           |
X+0x08000 +--------------------------------+
          |                                |
          |         Kernel Setup           |
          |                                |
          |       Real-mode kernel         |
          |            code                |
          |                                |
          |      Kernel Boot Sector        |
          |                                |
X         +--------------------------------+
          |                                |
          |          Bootloader            |
          |                                |
          +--------------------------------+
```

### **Understanding the memory regions**

| Region                | Purpose                                                           |
| --------------------- | ----------------------------------------------------------------- |
| Protected-mode kernel | Main kernel code, loaded at the 1 MB boundary in this layout.     |
| I/O memory hole       | Address-space region reserved for hardware and memory-mapped I/O. |
| BIOS reserved area    | Memory reserved for BIOS and firmware use.                        |
| Command line          | Contains kernel boot parameters.                                  |
| Stack/heap            | Temporary memory used by the kernel's real-mode setup code.       |
| Kernel setup          | Contains the kernel's real-mode initialization code.              |
| Kernel boot sector    | Contains the initial kernel boot code.                            |
| Bootloader            | GRUB and its associated data.                                     |

### **What is X?**

`X` represents the physical memory address where the kernel boot sector is loaded.

For example, the article uses:

```
X = 0x10000
```

Therefore:

```
Kernel boot sector starts at: 0x10000

Kernel setup region ends at:  0x18000

Stack/heap region ends at:    0x20000
```

These addresses are derived from the offsets in the diagram:

```
X + 0x8000  = 0x18000
X + 0x10000 = 0x20000
```

This is a useful way to understand how the bootloader and kernel organize memory before the main kernel initialization begins.

## **6. Transferring Control to the Kernel**

After loading the kernel into memory, GRUB must transfer execution to the kernel's entry point.

But before doing so, it must ensure that the required boot protocol information is available.

The process is:

1. Load the Linux kernel into memory.
    
2. Populate the required writable kernel setup header fields.
    
3. Prepare the kernel command line and other boot parameters.
    
4. Set up the required memory regions.
    
5. Transfer execution to the kernel's entry point.
    

The article gives the following entry address calculation:

$$ \text = 0x1000 + X + \text + 1 $$

Where:

- `X` is the address where the kernel boot sector was loaded.
    
- `sizeof(KernelBootSector)` is the size of the kernel boot sector.
    

Using the article's example:

`X = 0x10000`

The exact entry address depends on the kernel image layout and boot protocol requirements.

**Important:** This is the address calculation presented in the article, not a universal entry-point formula for every Linux kernel or boot protocol version. The Linux x86 boot protocol defines the actual entry conditions and offsets.

Once GRUB transfers control, execution begins in the kernel's setup code.

At this point, the bootloader has completed its responsibility.

## **7. Complete Boot Process – BIOS to Linux Kernel**

Let's connect this section with everything from the previous notes.

```
                  POWER ON
                     |
                     v
                CPU RESET
                     |
                     v
                RESET VECTOR
                0xFFFFFFF0
                     |
                     v
                BIOS FIRMWARE
                     |
                     v
           Hardware initialization
                     |
                     v
             Boot device selection
                     |
                     v
              BIOS loads MBR
                at 0x7C00
                     |
                     v
                  GRUB
                     |
                     v
                 boot.img
                     |
                     v
               diskboot.img
                     |
                     v
              GRUB core image
                     |
                     v
                grub_main()
                     |
                     v
              GRUB normal mode
                     |
                     v
               GRUB boot menu
                     |
                     v
             Select Linux entry
                     |
                     v
             GRUB boot command
                     |
                     v
             Load Linux kernel
                     |
                     v
          Populate kernel boot header
                     |
                     v
          Prepare memory and parameters
                     |
                     v
          Transfer execution to kernel
                     |
                     v
              KERNEL SETUP CODE
```

## **8. Key Takeaways**

|Concept|What to remember|
|---|---|
|Bootloader|Loads the operating system kernel and transfers execution to it.|
|GRUB 2|A commonly used Linux bootloader.|
|`boot.img`|Initial GRUB boot-sector code.|
|`diskboot.img`|Loads the remaining GRUB core image.|
|GRUB core image|Contains core functionality and filesystem support.|
|`grub_main()`|Initializes the GRUB environment.|
|Normal mode|Provides GRUB's menu and boot functionality.|
|Linux Boot Protocol|Defines how bootloaders must prepare and start the kernel.|
|Kernel setup header|Contains boot-related fields that the bootloader must populate as required.|
|Kernel setup code|Initial kernel code executed before the main protected-mode kernel.|
|Protected-mode kernel|Main kernel image, located at the 1 MB boundary in the described layout.|

### **The most important distinction**

There are two separate responsibilities:

**GRUB's responsibility:**

- Find and load the Linux kernel.
    
- Prepare the kernel's boot environment.
    
- Populate required boot information.
    
- Transfer execution to the kernel.
    

**Linux kernel's responsibility:**

- Continue initialization.
    
- Transition into the appropriate execution environment.
    
- Initialize memory management, hardware, and other kernel subsystems.
    

We have now reached the point where the Linux kernel starts executing its own setup code. The next section can explore what happens inside `arch/x86/boot/`.

---
# UEIF
The main difference is **who loads the bootloader and where the bootloader lives.**

With traditional BIOS, the firmware looks for bootloader code in the disk's boot sector (MBR). With UEFI, the firmware understands filesystems and can directly load an EFI executable (`.efi`) from an EFI System Partition (ESP).

Let's compare them.

## **1. Traditional BIOS + GRUB 2**

This is the boot process we've been studying.

```
                 POWER ON
                    |
                    v
                CPU RESET
                    |
                    v
              BIOS FIRMWARE
                    |
                    v
          Hardware initialization
                    |
                    v
           Select bootable device
                    |
                    v
          Read first disk sector
                    |
                    v
              MBR (512 bytes)
                    |
                    v
                boot.img
                    |
                    v
              diskboot.img
                    |
                    v
              GRUB core image
                    |
                    v
              GRUB boot menu
                    |
                    v
             Select Linux entry
                    |
                    v
             Load Linux kernel
                    |
                    v
          Transfer control to kernel
```

Key characteristics:

- BIOS executes in the legacy x86 environment.
    
- Bootloader code starts from the MBR boot sector.
    
- GRUB uses additional disk sectors to load its core image.
    
- The traditional BIOS boot path uses 16-bit Real Mode initially.
    

## **2. Modern UEFI + GRUB 2**

UEFI (Unified Extensible Firmware Interface) replaces the traditional BIOS boot interface with a more capable firmware environment.

One major difference: **UEFI can understand filesystems and load executable files directly.**

Instead of loading bootloader code from the MBR, UEFI loads an EFI executable from the EFI System Partition.

```
                 POWER ON
                    |
                    v
                CPU RESET
                    |
                    v
              UEFI FIRMWARE
                    |
                    v
          Hardware initialization
                    |
                    v
          UEFI Boot Manager
                    |
                    v
          Read BootOrder from
             UEFI NVRAM
                    |
                    v
          Locate EFI System
              Partition
                    |
                    v
          Read EFI executable
                    |
                    v
              grubx64.efi
                    |
                    v
             GRUB initialization
                    |
                    v
              GRUB boot menu
                    |
                    v
             Select Linux entry
                    |
                    v
             Load Linux kernel
                    |
                    v
             Load initramfs
                    |
                    v
          Transfer control to kernel
```

### **What is the EFI System Partition (ESP)?**

[Will installer mess with UEFI boot options, try to write MBR, or nuke existing grub menu? - Installation - Ubuntu Budgie Discourse](https://images.openai.com/static-rsc-4/3Oh9exsHwCedta2g-cYF9S05c7w8SJrYscRhpBs7WbWgqnXDIgAiHe7QwYCzpnI35tQAc5hDyn6jcFszc_uKvn5GCtZzewxFcG2yWwLwVTDGYGk6axFXmlIRqXONifQr91Psti3AjDi2-XKnyi1SzXODAPnCoT6C2q2fdsWZ-Cc?purpose=inline)

The ESP is a dedicated disk partition containing EFI bootloader executables and related boot files.

It is typically formatted with FAT32.

A typical ESP directory structure looks like this:

```
EFI System Partition
|
+-- EFI/
    |
    +-- BOOT/
    |   |
    |   +-- BOOTX64.EFI
    |
    +-- ubuntu/
        |
        +-- grubx64.efi
        +-- shimx64.efi
```

A few important files:

| File          | Purpose                                             |
| ------------- | --------------------------------------------------- |
| `BOOTX64.EFI` | Default x86-64 removable-media bootloader path.     |
| `grubx64.efi` | GRUB's UEFI executable.                             |
| `shimx64.efi` | Optional Secure Boot-compatible first-stage loader. |

The exact directory structure depends on the Linux distribution and installation.

### **How does UEFI know which EFI executable to load?**

UEFI maintains boot entries in NVRAM.

For example:

```
BootOrder:
    0001
    0002

Boot0001:
    Ubuntu -> \EFI\ubuntu\shimx64.efi

Boot0002:
    Windows Boot Manager -> \EFI\Microsoft\Boot\bootmgfw.efi
```

The UEFI Boot Manager uses these entries to determine which EFI executable to launch.

Notice that UEFI doesn't need to execute MBR bootloader code to find GRUB.

It can locate the ESP, read its filesystem, and load the executable.

## **3. What is different about CPU execution mode?**

This is particularly interesting considering what we learned about Real Mode.

|Feature|Legacy BIOS|UEFI (x86-64)|
|---|---|---|
|Initial CPU reset|Reset state|Reset state|
|Bootloader loading|Disk boot sector|EFI executable|
|Bootloader format|Raw machine code|PE/COFF executable|
|Initial bootloader environment|Real Mode|UEFI execution environment|
|Filesystem support|Generally through bootloader|Firmware provides filesystem access|
|Boot configuration|BIOS boot order|UEFI NVRAM boot entries|
|Partitioning|Commonly MBR|Commonly GPT|

On x86-64 UEFI systems, EFI applications execute in 64-bit mode.

This means GRUB doesn't need to begin with the same 16-bit boot-sector loading process used by traditional BIOS GRUB.

However, remember that the CPU still goes through its hardware reset sequence. UEFI firmware performs the early initialization and transitions the processor into the execution environment required by the firmware.

## **4. Does UEFI always need GRUB?**

No! This is another interesting detail.

Modern Linux kernels can include something called the **EFI Stub**.

This allows the Linux kernel itself to be loaded as a UEFI executable.

The boot process can therefore look like this:

```
              POWER ON
                  |
                  v
             UEFI FIRMWARE
                  |
                  v
            UEFI Boot Manager
                  |
                  v
          Locate EFI System Partition
                  |
                  v
            Load Linux kernel
             (EFI Stub)
                  |
                  v
          Kernel initialization
```

No GRUB is required in this particular boot path.

The EFI Stub provides the interface needed for UEFI firmware to load the Linux kernel directly.

## **5. The big picture: BIOS vs UEFI**

**Legacy BIOS**

Boot sector based

```
BIOS
 |
 v
MBR
 |
 v
GRUB boot.img
 |
 v
GRUB core
 |
 v
Linux kernel
```

**Modern UEFI**

EFI executable based

```
UEFI
 |
 v
UEFI Boot Manager
 |
 v
EFI System Partition
 |
 v
grubx64.efi
 |
 v
Linux kernel
```

### **6. One more concept worth knowing: ExitBootServices()**

UEFI provides services to EFI applications through something called **Boot Services**.

These services include:

- Memory allocation.
    
- Accessing loaded images.
    
- Accessing filesystem protocols.
    
- Device and hardware-related services.
    

When the Linux kernel takes over, it calls the UEFI `ExitBootServices()` function.

This tells firmware that the operating system is taking responsibility for the machine.

After this transition, UEFI Boot Services are no longer available to the operating system. Some UEFI Runtime Services remain available.

This is an important part of understanding how the Linux kernel takes control of the hardware.

**My recommendation for your kernel studies:** Keep both boot paths in mind, but continue following the BIOS path in _Linux Inside_ for now. It exposes the underlying x86 concepts particularly well: Real Mode, segmentation, A20, boot sectors, protected mode and memory layout.

When you reach `arch/x86/boot/`, we can compare how the kernel's setup code handles BIOS boot versus EFI boot.
