# Linux x86 Boot Flow

These diagrams combine the boot notes in this folder, from power-on through
early kernel setup, CPU validation, memory detection, and BIOS queries. BIOS
and UEFI are alternative firmware paths; both hand off to GRUB here. The kernel
portion shown is the early setup stage, not the full initialization of Linux.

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

    AF --> BA["Initialize heap with init_heap()"]
    BA --> BB{"CAN_USE_HEAP set?"}
    BB -->|Yes| BC["Calculate stack boundary: ESP - STACK_SIZE"]
    BB -->|No| BH["Continue setup; separate heap and stack if heap allocation is enabled"]
    BC --> BD["Calculate heap_end: heap_end_ptr + 0x200"]
    BD --> BE{"heap_end > stack_end?"}
    BE -->|Yes| BF["Set stack_end = heap_end"]
    BE -->|No| BG["Keep existing stack boundary"]
    BF --> BH
    BG --> BH

    BH --> BI["Validate CPU with validate_cpu()"]
    BI --> BJ["check_cpu(&cpu_level, &req_level, &err_flags)"]
    BJ --> BK["Check CPU features and vendor"]
    BK --> BL["Check required CPU level and long-mode support"]
    BL -->|Minimum level met| BM["CPU accepted"]
    BL -->|Minimum level not met| BN["Boot stopped: CPU is incompatible"]

    BM --> BO["Detect physical memory with detect_memory()"]
    BO --> BP{"Selected BIOS memory interface"}
    BP -->|E820| BQ["E820: INT 15h, AX=0xE820, EBX=continuation value"]
    BP -->|E801| BR["Legacy extended-memory interface"]
    BP -->|0x88| BS["Older extended-memory interface"]
    BQ --> BT["Set ECX=buffer size, EDX=SMAP, ES:DI=buffer"]
    BT --> BU["INT 15h / 0xE820"]
    BU --> BV["Store address, size, and type for each region"]
    BV --> BW{"EBX returned another entry?"}
    BW -->|Yes| BX["Set IREG.EBX=OREG.EBX and repeat"]
    BX --> BU
    BW -->|No| BY["Memory map complete"]
    BR --> BY
    BS --> BY
    BY --> BZ["Initialize keyboard with keyboard_init()"]
    BZ --> CA["INT 16h, AH=02h: read keyboard status"]
    CA --> CB["Store status flags in boot_params.kbd_status"]
    CB --> CC["INT 16h, AX=0305h: set repeat rate and delay"]
    CC --> CD["Query firmware and hardware information"]

    CD --> CE["query_mca: INT 15h, AH=C0h"]
    CD --> CF["query_ist: Intel SpeedStep BIOS query"]
    CD --> CG["query_apm_bios: INT 15h, AH=53h"]
    CD --> CH["query_edd: INT 13h, AH=41h and AH=48h"]
    CE --> CI["Copy BIOS system description table"]
    CF --> CJ["Store IST/processor BIOS information"]
    CG --> CK["Store legacy APM information"]
    CH --> CL["Store EDD drive information"]
    CI --> CM["Continue remaining kernel setup"]
    CJ --> CM
    CK --> CM
    CL --> CM

    click A "00-when-u-press-the-power-button.md" "Power and startup"
    click B "00-when-u-press-the-power-button.md" "Power and startup"
    click C "00-when-u-press-the-power-button.md" "Power and startup"
    click D "00-when-u-press-the-power-button.md" "CPU reset"
    click E "01-BIOS-startup.md" "CPU reset and BIOS"
    click F "01-BIOS-startup.md" "Reset vector"
    click G "01-BIOS-startup.md" "BIOS/UEFI firmware"
    click H "01-BIOS-startup.md" "BIOS startup"
    click M "01-BIOS-startup.md" "UEFI firmware startup"
    click J "02-bootloader.md" "Boot sector"
    click K "02-bootloader.md" "GRUB stages"
    click L "02-bootloader.md" "GRUB menu"
    click Q "02-bootloader.md" "Linux boot entry"
    click R "02-bootloader.md" "Boot parameters"
    click S "03-beginning-of-kernel-stage.md" "Kernel entry"
    click T "03-beginning-of-kernel-stage.md" "Kernel setup entry"
    click U "03-beginning-of-kernel-stage.md" "Kernel setup stage"
    click V "05-protected-mode.md" "Protected mode setup"
    click W "03-beginning-of-kernel-stage.md" "Stack and setup header"
    click X "03-beginning-of-kernel-stage.md" "Clear setup BSS"
    click Y "06-copying-boot-parameters-into-zeropage.md" "Kernel main and zeropage"
    click Z "06-copying-boot-parameters-into-zeropage.md" "Copy boot parameters"
    click AA "07-console-intilization.md" "Console initialization"
    click AC "07-console-intilization.md" "Early serial console"
    click AG "07-console-intilization.md" "Early console output"
    click AH "07-console-intilization.md" "Early console output"
    click BA "08-heap-cpu-initalization-memory-detection.md" "Heap initialization"
    click BB "08-heap-cpu-initalization-memory-detection.md" "CAN_USE_HEAP"
    click BI "08-heap-cpu-initalization-memory-detection.md" "CPU validation"
    click BJ "08-heap-cpu-initalization-memory-detection.md" "check_cpu"
    click BO "08-heap-cpu-initalization-memory-detection.md" "Memory detection"
    click BQ "08-heap-cpu-initalization-memory-detection.md" "E820 memory detection"
    click BZ "08-heap-cpu-initalization-memory-detection.md" "Keyboard initialization"
    click CE "08-heap-cpu-initalization-memory-detection.md" "MCA query"
    click CF "08-heap-cpu-initalization-memory-detection.md" "Intel SpeedStep query"
    click CG "08-heap-cpu-initalization-memory-detection.md" "APM query"
    click CH "08-heap-cpu-initalization-memory-detection.md" "EDD query"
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
                         |
                         v
                   Initialize heap (init_heap())
                         |
                         v
                   Is CAN_USE_HEAP set?
                         |
              +-----------+-----------+
              |                       |
             Set                     Not set
              v                       v
       stack_end = ESP - STACK_SIZE  Skip heap allocation
              |                       |
              v                       |
       heap_end = heap_end_ptr + 0x200
              |
                         v
                   If heap_end > stack_end:
                   set stack_end = heap_end
                         |
                         v
                   Heap and stack boundaries are separated
                          |
                          v
                    Both heap branches continue
                          |
                          v
                   Validate CPU (validate_cpu())
                         |
                         v
                   check_cpu(&cpu_level, &req_level, &err_flags)
                         |
                         v
                   Check CPU features, vendor, and long-mode support
                         |
                         v
                   Does cpu_level meet req_level?
                         |
              +----------+----------+
              |                     |
             Yes                   No
              v                     v
       CPU is accepted       Stop: CPU is incompatible
              |
              v
       Detect physical memory (detect_memory())
              |
              +-------------------------+
              |                         |
              v                         v
       E820 (INT 15h / E820)     E801 or INT 15h / 0x88
              |                         (legacy interfaces)
              v                         |
       Set AX=E820, CX=buffer size,   |
       DX=SMAP, ES:DI=buffer         |
              |                         |
              v                         |
       EBX=0, call INT 15h           |
              |                         |
              v                         |
       Store region address, size, and type
              |
              v
       Copy returned EBX as next continuation value
       and repeat until EBX indicates the map is complete
              |                         |
              +----------+--------------+
                         v
              Physical memory map is complete
                         |
                         v
              Initialize keyboard (keyboard_init())
                         |
                         v
              INT 16h / AH=02h: read keyboard status
                         |
                         v
              Store boot_params.kbd_status
                         |
                         v
              INT 16h / AX=0305h: set repeat rate and delay
                         |
                         v
              Query firmware and hardware information
                         |
              +----------+----------+-----------+
              |          |          |           |
              v          v          v           v
          query_mca  query_ist  query_apm_bios  query_edd
              |          |          |           |
              v          v          v           v
       INT 15h/C0h  SpeedStep  INT 15h/53h  INT 13h/41h
       system table    BIOS       APM status   check EDD support
                                              |
                                              v
                                         INT 13h/48h
                                         retrieve drive info
              |          |          |           |
              +----------+----------+-----------+
                         |
                         v
              Continue remaining kernel setup
```

### Diagram step sources

|Diagram step|Source file|
|---|---|
|Power button, PSU, PWR_OK, CPU reset|[00-when-u-press-the-power-button.md](00-when-u-press-the-power-button.md)|
|Reset vector and BIOS startup|[01-BIOS-startup.md](01-BIOS-startup.md)|
|UEFI, GRUB stages, boot menu, and kernel handoff|[02-bootloader.md](02-bootloader.md)|
|Kernel setup entry, stack, and setup `.bss`|[03-beginning-of-kernel-stage.md](03-beginning-of-kernel-stage.md)|
|Segment and protected-mode setup|[05-protected-mode.md](05-protected-mode.md)|
|`copy_boot_params()` and zeropage|[06-copying-boot-parameters-into-zeropage.md](06-copying-boot-parameters-into-zeropage.md)|
|`console_init()` and early VGA/serial output|[07-console-intilization.md](07-console-intilization.md)|
|Heap, CPU validation, memory detection, keyboard, MCA, IST, APM, and EDD|[08-heap-cpu-initalization-memory-detection.md](08-heap-cpu-initalization-memory-detection.md)|

`putchar()` sends characters to BIOS video output and also sends them to the
serial port when `early_serial_base` is nonzero. The serial route is enabled
when `console_init()` successfully parses an `earlyprintk` setting. The message
shown above is printed only when the kernel command line contains `debug`.

After early setup, `init_heap()` separates the heap from the reserved stack
space, `validate_cpu()` checks that the processor meets the kernel requirements,
and `detect_memory()` builds a physical memory map. E820 remains the preferred
interface for usable-memory details, while E801 and interrupt `0x15` function
`0x88` provide legacy fallbacks. Keyboard state and repeat settings are then
initialized, and the setup code queries MCA, Intel SpeedStep, APM, and EDD
information through the BIOS.

The BIOS and UEFI sections describe alternative ways to start GRUB. Details
such as the GRUB stages, setup entry sequence, early console behavior, heap
initialization, CPU validation, memory detection, and BIOS queries are
summarized from [08-heap-cpu-initalization-memory-detection.md](08-heap-cpu-initalization-memory-detection.md)
and the other notes in this directory; exact implementation details can vary
by platform and kernel version.

---

- Generated by LLM.
- Reviewed by me.
