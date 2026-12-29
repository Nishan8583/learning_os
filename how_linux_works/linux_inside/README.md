# Linux x86 Boot Flow

These diagrams combine the boot notes in this folder, from power-on through
early kernel setup and its first console message. BIOS and UEFI are alternative
firmware paths; both hand off to GRUB here. The kernel portion shown is the
early setup stage, not the full initialization of Linux.

## Mermaid diagram

```mermaid
flowchart TD
    A["Power button"] --> B["Motherboard and PSU power up"]
    B --> C["PSU signals Power Good (PWR_OK)"]
    C --> D["CPU reset"]
    D --> E["CPU starts in Real Mode"]
    E --> F["Reset vector: 0xFFFFFFF0"]
    F --> G{"Firmware boot path"}

    G -->|Legacy BIOS| H["BIOS initialization and hardware detection"]
    H --> I["BIOS selects boot device"]
    I --> J["Load boot sector / MBR at 0x7C00"]
    J --> K["GRUB boot.img, diskboot.img, and core image"]
    K --> L["GRUB initialization and boot menu"]

    G -->|UEFI| M["UEFI hardware initialization"]
    M --> N["UEFI Boot Manager reads BootOrder from NVRAM"]
    N --> O["Locate EFI System Partition"]
    O --> P["Load GRUB EFI executable (for example, grubx64.efi)"]
    P --> L

    L --> Q["Select Linux entry"]
    Q --> R["Load kernel, initramfs, command line, and boot parameters"]
    R --> S["Transfer control to kernel entry point"]
    S --> T["_start in arch/x86/boot/header.S"]
    T --> U["Skip kernel header to start_of_setup"]
    U --> V["Unify segment registers; clear Direction Flag"]
    V --> W["Set up stack; verify setup signature"]
    W --> X["Clear setup .bss"]
    X --> Y["call main() in arch/x86/boot/main.c"]
    Y --> Z["copy_boot_params(): copy setup header into boot_params.hdr"]
    Z --> AA["console_init()"]
    AA --> AB{"earlyprintk option found?"}
    AB -->|Yes| AC["Initialize serial port; set early_serial_base"]
    AB -->|No| AD["Continue without early serial"]
    AC --> AE{"debug option present?"}
    AD --> AE
    AE -->|No| AF["Continue kernel setup"]
    AE -->|Yes| AG["puts: early console in setup code"]
    AG --> AH["putchar() for each character"]
    AH --> AI["BIOS video output via interrupt 0x10"]
    AH --> AJ{"early_serial_base != 0?"}
    AJ -->|Yes| AK["serial_putchar() via serial port I/O"]
    AJ -->|No| AL["No serial copy"]
    AI --> AM["VGA monitor"]
    AK --> AN["Serial terminal"]
    AL --> AF
    AM --> AF
    AN --> AF
```

## Plain-text diagram

```text
POWER BUTTON
    |
    v
Motherboard + PSU power up
    |
    v
Power Good (PWR_OK)
    |
    v
CPU reset -> Real Mode -> Reset vector 0xFFFFFFF0
    |
    v
Choose firmware boot path
    |
    +-- BIOS: BIOS initialization -> select boot device
    |          -> load boot sector / MBR at 0x7C00
    |          -> GRUB boot.img -> diskboot.img -> GRUB core
    |
    +-- UEFI: UEFI initialization -> Boot Manager reads BootOrder
               from NVRAM -> EFI System Partition
               -> GRUB EFI executable (for example, grubx64.efi)
    |
    v
Both paths continue at GRUB initialization -> boot menu -> select Linux entry
    |
    v
Load kernel, initramfs, command line, and boot parameters
    |
    v
Transfer control to kernel entry point
    |
    v
_start (arch/x86/boot/header.S)
    |
    v
Skip kernel header -> start_of_setup
    |
    v
Unify segment registers -> clear Direction Flag
    |
    v
Set up stack -> verify setup signature -> clear setup .bss
    |
    v
call main() (arch/x86/boot/main.c)
    |
    v
copy_boot_params()
    |
    v
Copy setup_header into boot_params.hdr
    |
    v
console_init() searches command line for earlyprintk
    |
    +-- Found: initialize serial port; early_serial_base != 0
    |
    v
Is the debug option present?
    |
    +-- No --> Continue kernel setup
    |
    +-- Yes
         |
         v
       puts("early console in setup code\n")
         |
         v
       putchar() for each character
         |
         +-----------------------------+
         |                             |
         v                             v
       bios_putchar()               If early_serial_base != 0:
         |                             serial_putchar()
         v                                |
       BIOS interrupt 0x10                v
         |                             Serial port I/O
         v                                |
       VGA monitor                         v
                                      Serial terminal
         \                             /
          +--------> Continue kernel setup
```

`putchar()` sends characters to BIOS video output and also sends them to the
serial port when `early_serial_base` is nonzero. The serial route is enabled
when `console_init()` successfully parses an `earlyprintk` setting. The message
shown above is printed only when the kernel command line contains `debug`.

The BIOS and UEFI sections describe alternative ways to start GRUB. Details
such as the GRUB stages, setup entry sequence, and early console behavior are
summarized from the notes in this directory; exact implementation details can
vary by platform and kernel version.

---

- Generated by LLM.
- Reviewed by me.
