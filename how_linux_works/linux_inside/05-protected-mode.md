# **Protected Mode – x86 Architecture (Linux Kernel)**

Based on the provided _Linux Inside_ material, covering pages 23–27.

## **1. What is Protected Mode?**

**Protected Mode** was introduced in the x86 architecture in 1982 and became the primary operating mode from the Intel 80286 until Intel 64 and Long Mode.

Its primary purpose was to overcome the memory limitations of Real Mode.

### **Real Mode vs Protected Mode**

|Feature|Real Mode|Protected Mode|
|---|---|---|
|Address bus|20-bit|32-bit|
|Maximum addressable memory|1 MB|4 GB|
|Segmentation|Fixed 64 KB segments|Descriptor-based segments|
|Paging|Not supported|Supported|
|Memory management|Limited|Segmentation + Paging|

Protected Mode introduced two independent memory-management mechanisms:

1. **Segmentation** – Defines memory segments, their locations, sizes and access permissions.
    
2. **Paging** – Provides virtual memory management and address translation.
    

_This section focuses on segmentation. Paging is covered separately in the source._

## **2. Segmentation in Protected Mode**

In Real Mode, the physical address was calculated using:

$$[ PhysicalAddress = Segment \times 16 + Offset ]$$

Protected Mode completely redesigned segmentation.

Instead of fixed-size 64 KB segments, each segment is described by a structure called a **Segment Descriptor**.

Segment descriptors are stored inside the **Global Descriptor Table (GDT)**.

### **Global Descriptor Table (GDT)**

The GDT is a data structure stored in memory. It contains segment descriptors describing memory segments.

Important characteristics:

- Each segment descriptor is 64 bits (8 bytes).
    
- The GDT can reside at different memory locations.
    
- Its address and size are stored in the GDTR register.
    

**GDTR (Global Descriptor Table Register)**

GDTR is a 48-bit register containing:

|Field|Size|Description|
|---|---|---|
|Limit|16 bits|Size/limit of the GDT|
|Base|32 bits|Starting address of the GDT|

The `lgdt` instruction loads the GDT's base address and limit into GDTR.

```
lgdt gdt
```

**Relationship between GDT and GDTR**

```mermaid

flowchart TD
    A["GDTR Register"] --> B["GDT Base Address"]
    B --> C["Global Descriptor Table"]
    C --> D["Segment Descriptor 1"]
    C --> E["Segment Descriptor 2"]
    C --> F["Segment Descriptor N"]

```

## **3. Understanding Segment Descriptors**

**Each segment descriptor is `64 bits` and describes a memory segment.**

It contains the following important fields:

| Field | Size    | Purpose                                     |
| ----- | ------- | ------------------------------------------- |
| Base  | 32 bits | Starting address of the segment             |
| Limit | 20 bits | Defines the segment's size                  |
| Type  | 4 bits  | Defines segment type and access permissions |
| S     | 1 bit   | Identifies system vs code/data descriptor   |
| DPL   | 2 bits  | Descriptor privilege level                  |
| P     | 1 bit   | Indicates whether the segment is present    |
| AVL   | 1 bit   | Available for software use                  |
| L     | 1 bit   | Indicates 64-bit code segment               |
| D/B   | 1 bit   | Default operand size / big flag             |
| G     | 1 bit   | Granularity of the segment limit            |

```
  63       56 55 54 53 52 51    48 47 46 45 44 43 42 41 40 39    32
 +-----------+--+--+--+--+--------+--+-----+--+--+--+--+--+--------+
 | BASE      |G |D/B|L |AVL| LIMIT |P | DPL |S |E |W |A | BASE     |
 | 31:24     |  |   |  |   | 19:16 |  |     |  |  |  |  | 23:16   |
 +-----------+--+--+--+--+--------+--+-----+--+--+--+--+--+--------+

  31                              16 15                              0
 +----------------------------------+----------------------------------+
 |            BASE 15:0             |            LIMIT 15:0            |
 +----------------------------------+----------------------------------+
```


### **3.1 Segment Limit**

The Limit field is 20 bits, distributed across two portions of the descriptor:

- Bits 0–15
    
- Bits 16–19
    

The G (Granularity) bit ***determines how the limit is interpreted***.

| G   | Limit     | Segment size      |
| --- | --------- | ----------------- |
| 0   | `0`       | 1 byte            |
| 1   | `0`       | 4096 bytes (4 KB) |
| 0   | `0xFFFFF` | 1 MB              |
| 1   | `0xFFFFF` | 4 GB              |

**Important:**

- G = 0: Limit is interpreted in bytes.
    
- G = 1: Limit is interpreted in units of 4096 bytes (4 KB).
    

When G = 1, the limit is effectively shifted left by 12 bits.

$$[ 20 + 12 = 32 \text{ bits} ]$$

This allows a maximum segment size of approximately 4 GB.

The source describes the segment size as:

$$[ SegmentSize = SegmentLimit + 1 ]$$

### **3.2 Segment Base**

The Base field is 32 bits and defines the starting ***physical address of the segment***.

Its bits are distributed across the descriptor:

- Bits 0–15
    
- Bits 32–39
    
- Bits 56–63
    

### **3.3 Descriptor Type (S bit)**

The S bit determines whether the descriptor represents a ***system segment or a code/data segment***.

|S|Descriptor type|
|---|---|
|0|System segment|
|1|Code or data segment|

If S = 1, the Ex (Executable) bit determines the segment type:

- Ex = 0 → Data segment.
    
- Ex = 1 → Code segment.
    

Stack segments are data segments and must support read/write access.

## **4. Code and Data Segment Attributes**

The Type field determines what operations are permitted on a segment.

### **4.1 Data Segment**

The data segment attributes include:

|Attribute|Meaning|
|---|---|
|E|Expansion direction|
|W|Writable|
|A|Accessed|
[Expansion Direction](#expansion-direction)
**E – Expansion direction**

- E = 0 → Expand upward.
    
- E = 1 → Expand downward.
    

**W – Writable**

- W = 0 → Read-only.
    
- W = 1 → Read/write.
    

Read access is always permitted on data segments.

**A – Accessed**

Indicates whether the processor has accessed the segment.

### **4.2 Code Segment**

Code segment attributes include:

|Attribute|Meaning|
|---|---|
|C|Conforming|
|R|Readable|
|A|Accessed|

**C – Conforming**

- C = 0 → Code can only be executed from the same privilege level.
    
- C = 1 → Code can be executed from a lower privilege level.
    

**R – Readable**

- R = 0 → Execute-only.
    
- R = 1 → Execute/read.
    

Write access is never allowed on code segments.

### **Quick comparison**

|Attribute|Data segment|Code segment|
|---|---|---|
|Bit 43|E (Expansion)|C (Conforming)|
|Bit 42|Not used for listed data attributes|—|
|Bit 41|W (Writable)|R (Readable)|
|Bit 40|A (Accessed)|A (Accessed)|

## **5. Other Important Descriptor Fields**

### **DPL – Descriptor Privilege Level**

A 2-bit field that specifies the privilege level of the segment.

Possible values:

|DPL|Privilege|
|---|---|
|0|Most privileged|
|1|Less privileged|
|2|Less privileged|
|3|Least privileged|

### **P – Present Bit**

Indicates whether the segment is present in memory.

- P = 0 → Segment is considered invalid; processor refuses access.
    
- P = 1 → Segment is present.
    

### **AVL – Available Bit**

Available for software use. The source mentions that Linux ignores this bit.

### **L – Long Mode Bit**

Indicates whether a code segment contains native 64-bit code.

- L = 0 → Not a 64-bit code segment.
    
- L = 1 → 64-bit code segment.
    

### **D/B – Default/Big Bit**

Represents the default operand size:

- D/B = 0 → 16-bit.
    
- D/B = 1 → 32-bit.
    

## **6. Segment Selectors**

In Protected Mode, segment registers contain **segment selectors**, rather than directly representing segment base addresses.

A segment selector is a 16-bit structure.

It contains three fields:

| Field | Size    | Purpose                     |
| ----- | ------- | --------------------------- |
| Index | 13 bits | Identifies the descriptor   |
| TI    | 1 bit   | Selects GDT or LDT          |
| RPL   | 2 bits  | Requester's privilege level |

### **6.1 Index**

Specifies the index number of the segment descriptor in the GDT or LDT.

### **6.2 TI – Table Indicator**

Determines which descriptor table should be searched.

- TI = 0 → Global Descriptor Table (GDT).
    
- TI = 1 → Local Descriptor Table (LDT).
    

### **6.3 RPL – Requester's Privilege Level**

Specifies the privilege level requested by the selector.

### **Segment Selector layout**

```

15                         3   2       1       0
+----------------------------+-------+-----------+
|           Index            |  TI   |    RPL    |
+----------------------------+-------+-----------+
           13 bits             1 bit    2 bits
```
## **7. Segment Registers: Visible and Hidden Parts**

Every segment register has two parts:

1. **Visible part:** Stores the segment selector.
    
2. **Hidden part:** Stores the segment descriptor information.
    

The hidden part contains:

- Base address
    
- Segment limit
    
- Attributes
    
- Flags
    

### **How address translation works**

When a segment selector is loaded into a segment register:

1. The CPU reads the selector's Index field.
    
2. The TI field determines whether to search the GDT or LDT.
    
3. The CPU locates the corresponding segment descriptor.
    
4. The descriptor is loaded into the hidden part of the segment register.
    
5. The CPU uses the descriptor's Base address and the supplied Offset to calculate the linear address.
    

$$[ LinearAddress = Base + Offset ]$$

If paging is disabled:

$$[ LinearAddress = PhysicalAddress ]$$

If paging is enabled, the linear address is subsequently translated into a physical address through paging.

### **Translation flow**
```mermaid

flowchart TD
    A["Segment Selector"] --> B["Extract Index and TI"]
    B --> C["Locate Descriptor in GDT/LDT"]
    C --> D["Load Descriptor into Hidden Register"]
    D --> E["Get Segment Base"]
    E --> F["Base + Offset"]
    F --> G["Linear Address"]
    G --> H{"Paging enabled?"}
    H -->|No| I["Physical Address"]
    H -->|Yes| J["Paging Translation"]
    J --> I

```

## **8. Transition from Real Mode to Protected Mode**

Before executing Protected Mode code, the kernel must perform several steps.

### **Transition algorithm**

**Step 1 – Disable interrupts**

Prevents interrupts from interfering with the transition.

**Step 2 – Describe and load the GDT**

Create the GDT and load its address and limit into GDTR using `lgdt`.

**Step 3 – Set the PE bit in CR0**

CR0 is Control Register 0.

Its PE bit (Protection Enable) controls Protected Mode.

Setting PE to 1 enables Protected Mode.

**Step 4 – Jump to Protected Mode code**

Perform a jump to the code intended to execute in Protected Mode.

### **Transition flow**

```mermaid

flowchart TD
    A["Real Mode"] --> B["Disable Interrupts"]
    B --> C["Create GDT"]
    C --> D["Load GDT using lgdt"]
    D --> E["Set PE bit in CR0"]
    E --> F["Far Jump to Protected Mode Code"]
    F --> G["Protected Mode"]

```

## **9. Linux Kernel Connection**

The source points to the following Linux kernel file:

```
arch/x86/boot/main.c
```

It contains routines responsible for early kernel initialization, including:

- Keyboard initialization.
    
- Heap initialization.
    
- Other preparation routines.
    

The transition to Protected Mode is discussed further in the subsequent section of the source.

## **10. Quick Revision**

| Concept            | Remember                                     |
| ------------------ | -------------------------------------------- |
| Protected Mode     | Introduced to overcome Real Mode limitations |
| Addressable memory | Up to 4 GB                                   |
| GDT                | Stores segment descriptors                   |
| GDTR               | Stores GDT base and limit                    |
| `lgdt`             | Loads GDT information into GDTR              |
| Segment Descriptor | 64-bit structure                             |
| Segment Limit      | 20-bit field                                 |
| Segment Base       | 32-bit field                                 |
| G bit              | Controls segment-limit granularity           |
| S bit              | System vs code/data descriptor               |
| DPL                | Segment privilege level                      |
| P bit              | Segment present                              |
| L bit              | 64-bit code segment                          |
| D/B bit            | 16/32-bit default operand size               |
| Segment Selector   | 16-bit structure                             |
| TI                 | GDT vs LDT                                   |
| RPL                | Requester's privilege level                  |
| CR0.PE             | Enables Protected Mode                       |

## **11. Things to Understand Before Moving On**

Make sure you can explain these without referring to the notes:

1. Why did x86 need Protected Mode?
    
2. What is the difference between a GDT and GDTR?
    
3. Why does a segment descriptor need both Base and Limit?
    
4. How does the G bit affect the maximum segment size?
    
5. What information does a segment selector contain?
    
6. What happens when a segment selector is loaded into a segment register?
    
7. How does the CPU calculate a linear address?
    
8. What are the four steps involved in entering Protected Mode?
    

**The most important mental model:**

The GDT describes memory segments. A segment selector identifies a descriptor. The CPU loads that descriptor into a segment register's hidden part and uses its Base and Limit when accessing memory.

This is the foundation for understanding how the Linux kernel transitions from Real Mode into Protected Mode before eventually entering 64-bit Long Mode.


----
# Expansion Direction


In x86 Protected Mode, **Expand Up / Expand Down** describes the direction in which a **data segment's valid address range grows**.

It determines which offsets are considered valid when accessing the segment.

## **1. Expand Up (E = 0)**

This is the normal type of data segment.

The valid offsets start at `0` and go up to the segment limit.

For example, suppose:

```
Base  = 0x1000
Limit = 0x0FFF
```

The valid offset range is:

```
0x0000 ──────────────── 0x0FFF
  |                         |
  +-------------------------+
       Valid addresses
```

The corresponding linear address range is:

```
0x1000 ──────────────── 0x1FFF
```

Anything above the limit is invalid.

## **2. Expand Down (E = 1)**

Here, the valid offsets are above the segment limit, rather than below it.

For example, suppose:

```
Base  = 0x1000
Limit = 0x0FFF
D/B   = 1 (32-bit segment)
```

The valid offset range becomes:

```
0x1000 ──────────────── 0xFFFFFFFF
  |                         |
  +-------------------------+
       Valid addresses
```

Offsets at or below `0x0FFF` are invalid.

## **3. Why does Expand Down exist?**

Expand-down segments were designed to support stack segments.

Think about how a stack grows:

- A stack commonly grows toward lower memory addresses.
    
- As data is pushed onto the stack, the stack pointer decreases.
    
- An expand-down segment allows the valid offset range to extend toward lower addresses as the stack grows.
    

There is an important distinction: **the segment's valid range is above its limit, while the stack itself grows downward within that range.**

## **4. Quick comparison**

|Property|Expand Up (E=0)|Expand Down (E=1)|
|---|---|---|
|Valid offsets|0 to Limit|Limit + 1 to maximum|
|Typical use|Normal data|Stack segments|
|Invalid region|Above Limit|At/below Limit|

**The key takeaway:**

Expand Up means offsets must be less than or equal to the segment limit.

Expand Down means offsets must be greater than the segment limit.

One additional detail: the maximum valid offset is determined by the D/B bit (16-bit or 32-bit addressing).