# HP 35s Emulator `.ep` File Format

## Scope

This page documents the binary `.ep` state-file format used by the Windows HP 35s emulator.

The format stores more than user programs. It contains simulator state, processor and peripheral data, display state, program-control information, and the calculator's shared code and data memory.

This document combines established reverse-engineering results with newer findings that are still being validated. Technical findings are retained even where a detail is not yet fully understood.

## Conventions

Unless stated otherwise:

- Table offsets are decimal file offsets.
- Hexadecimal values use the `0x` prefix or an `h` suffix.
- A `Word` is a 16-bit unsigned value.
- Multi-byte values are stored in little-endian order.
- `Pointer` means a 16-bit address or reference used by the emulated firmware. A pointer is not necessarily a file offset.
- Item-relative offsets begin at zero for each 35-byte item.

Three address spaces must be kept separate:

1. **File offset**: Position inside the `.ep` file.
2. **Emulated address**: Address used by the SPLB31A/F6502 environment.
3. **Item-relative offset**: Position inside a 35-byte data item.

## Some details

### Software

The following properties have been established during analysis:

- The HP 35s has a limit of 26 global program labels, `A` through `Z`.
- Variables, numbers, equations, and related data objects are allocated in 35-byte items.
- Multi-byte values are stored in little-endian order.
- One encoded HP 35s program command has a length of 3 bytes.
- After memory has been cleared, 30,192 bytes are available for variables and programs.
- Programs are stored at the end of the shared memory region.
- Program commands are stored toward descending addresses.
- The calculator reports used memory through `Shift` `MEM`.
- The program checksum is displayed through `Shift` `MEM`, followed by `Ctrl` `SHOW`.
- The program-checksum algorithm is a variant of CRC-16-CCITT.
- Internal pointers have a size of 16 bits.

The 3-byte program commands are encoded HP 35s calculator instructions. They must not be confused with the machine-code instructions of the underlying F6502 processor core.

## Hardware

- Internal photographs show the processor and memory under epoxy blobs.
- The chips are most likely mounted using chip-on-board construction.
- The low-power SRAM has a capacity of 256 Kbit, equivalent to 32 KiB.
- The microcontroller is based on a 6502-compatible core and uses masked ROM.
- The controller is identified as an SPLB31A from Sunplus or GPLB31A from Generalplus.

The hardware background helps explain identifiers found in the state file, but the `.ep` file remains a simulator serialization format. Not every serialized structure must be a direct byte-for-byte image of a physical hardware register block.

### Internal Number Representation

Unlike modern computer architectures that store numbers as binary floats or doubles (IEEE 754), the HP 35s simulator follows the hardware logic of the SunPlus microcontroller. 

- **Decimal Accuracy:** Numbers are strictly stored and processed as **Packed BCD (Binary Coded Decimal)**.
- **Nibble-Based Architecture:** Every decimal digit is split into **4-bit blocks (nibbles)**. This prevents binary rounding errors and ensures that financial and scientific calculations match the physical calculator bit for bit.
- **Universal 35-Byte Slots:** Whether a number is standard user input, a variable (A-Z), or part of an equation, it is mapped into the same core 35-byte data structures within the RAM segment.

## File Header Structure

The `.ep` state file starts with simulator configuration and initialization data.

The header includes explicit simulator, processor, and processor-core identifiers. It also contains power state, timers, and several binary regions.

| Offset | Data Type | Size | Name | Content / Description |
| :--- | :--- | :--- | :--- | :--- |
| 0 | C-String | 28 | `szFileId` | ASCII-String Zero Terminated: `"SPLB3X-SIMULATOR-STATE-FILE"` |
| 28 | ByteArray | 44 | `rgbCpuState` | **CPU Registers:** Emulated 6502 core registers (A, X, Y, SP, PC, Status flags) and transient keyboard matrix interrupts. |
| 72 | Byte | 1 | `bIsOn` | Power State: `0x01` if the calculator is turned on, `0x00` if it is in sleep/off mode. |
| 73 | ByteArray | 99 | `rgbIoState` | **Memory-Mapped I/O:** Hardware I/O port configurations, pin mappings, and peripheral registers of the SPLB31A chip. |
| 172 | Word | 2 | `wTimer1` | Hardware system timer tick count (elapsed seconds since last hard reset). |
| 174 | ByteArray | 206 | `rgbTimerConfig`| **Prescalers & Interrupts:** Core hardware timer interval configurations, interrupt vectors, and system tick cache. |
| 380 | C-String | 8 | `szProcId` | ASCII-String Zero Terminated: `"SPLB31A"` (The SunPlus Processor ID). |
| 388 | ByteArray | 248 | `rgbReserved1` | Internal simulator alignment buffer (defaulted to `0x00`). |
| 636 | C-String | 6 | `szCoreId` | ASCII-String Zero Terminated: `"F6502"` (The custom 6502 CPU Core ID). |
| 642 | ByteArray | 254 | `rgbCpuStack` | **6502 Page 1 Stack:** Direct mirror of the CPU hardware stack area (`0x0100`–`0x01FF`) containing active subroutine return addresses (`XEQ`/`RTN`). |
| 896 | ByteArray | 376 | `rgbReserved2` | System padding area to align the subsequent Display section precisely at offset 1272d. |

## Display & LCD Controller Section

This section captures the complete optical and structural state of the liquid crystal display (LCD) at the moment of saving. The HP 35s features a two-line alphanumeric dot-matrix display along with several hardware status indicators (like RPN, ALG, SHIFT, RAD, etc.). 

The entire block is safely wrapped inside two framing control bytes (`bStartId` and `bEndId` set to `0x47`). It preserves the raw pixel maps, the controller's character generator RAM (CGRAM), and session-specific uptime counters used by the firmware to track active user interaction.

| Offset | Data Type | Size | Name | Content / Description |
| :--- | :--- | :--- | :--- | :--- |
| 1272 | Byte | 1 | `bStartId` | Section Start Marker: Always `0x47`. |
| 1273 | ByteArray | 1403 | `rgbLcdCtrlState` | **LCD Controller & CGRAM State:** Holds the configuration of the display driver, active cursor blinking flags, internal font pointer configurations, and the Character Generator RAM. |
| 2676 | Word | 2 | `wTimer2` | Session Timer A: Elapsed active seconds since the calculator was last turned on. |
| 2678 | Word | 2 | `wTimer3` | Session Timer B: Mirror/redundant runtime counter used by the power-saving auto-off (AOFF) logic. |
| 2680 | ByteArray | 96 | `rgbLcdVram` | **LCD Video RAM (Framebuffer):** A direct 96-byte hardware matrix map of the active pixel segments on the screen. It caches what is visually printed on the two lines and the indicator symbols. |
| 2776 | ByteArray | 417 | `rgbLcdDriverPad` | Peripheral hardware driver padding and synchronization data required by the SunPlus display subsystem. |
| 3193 | Byte | 1 | `bEndId` | Section End Marker: Always `0x47`. |

## Program Index

Directly following the Display section, this memory block manages the execution state of user programs and indexes all active labels within the RAM pool. 

Since the HP 35s has a hardware limitation of exactly 26 labels (A through Z), the SunPlus firmware maintains a static 26-entry routing table here. Each entry consists of a 1-byte Label Identifier and a 16-bit execution pointer. This allows instant lookups for `GTO` and `XEQ` commands, translating labels directly into absolute memory offsets within the descending Code Segment.

| Offset | Data Type | Size (Bytes) | Name | Content / Description |
| :--- | :--- | :--- | :--- | :--- |
| 3194 | ByteArray | 253 | `rgbPrgCtrlPad` | Internal execution subsystem alignment and interpreter flags. |
| 3447 | Word | 2 | `pPrgCnt` | **Program Counter:** 16-bit execution pointer tracking the current instruction offset in the active program. |
| 3449 | Byte | 1 | `bLbl01_ID` | Label 1 Identifier: `0x01` = A, `0x02` = B ... `0x1A` = Z. (Set to `0xFF` if unused). |
| 3450 | Word | 2 | `pPrgOfs01` | **Label 1 Pointer:** 16-bit RAM address pointing to the first instruction of Label 1 (or `0x0000` if unused). |
| 3452 | Byte | 1 | `bLbl02_ID` | Label 2 Identifier (e.g., `0x02` for `LBL B`, or `0xFF` if unused). |
| 3453 | Word | 2 | `pPrgOfs02` | **Label 2 Pointer:** 16-bit RAM address pointing to the first instruction of Label 2. |
| ... | ... | ... | ... | *[Sequential 3-byte blocks tracking Labels 3 to 25]* |
| 3624 | Byte | 1 | `bLbl26_ID` | Label 26 Identifier (The final slot, mapped to `LBL Z` if active). |
| 3625 | Word | 2 | `pPrgOfs26` | **Label 26 Pointer:** 16-bit RAM address pointing to the first instruction of Label 26. |
| 3627 | ByteArray | 131 | `rgbPrgStatePad` | Transient register cache for the interpreter, syncing multi-line step navigation (`PRGM` mode). |
| 3758 | ByteArray | 3 | `rgbCurrInstr` | **Instruction Register:** Holds the raw 3-byte opcode of the currently executing (or last processed) program instruction. |

## Program Control Section

The Program Control section acts as the central execution engine of the calculator. Instead of parsing the entire memory space sequentially during runtime, the SunPlus firmware utilizes this block to track execution pointers, subroutines, active system flags, and user-defined label boundaries. 

Crucially, it contains a static 26-entry index table for **Labels A through Z**. Each entry contains a specific code pointer, allowing the calculator to instantly look up a label's location during an `XEQ` or `GTO` instruction without lag.

| Offset | Data Type | Size | Name | Content / Description |
| :--- | :--- | :--- | :--- | :--- |
| 3194 | Word | 2 | `pPrgCnt` | **Program Counter (PC):** 16-bit physical RAM pointer to the currently executing or selected 3-byte opcode in the code segment. |
| 3196 | Word | 2 | `pPrgTop` | **PRGM TOP Pointer:** Fixed pointer defining the logical boundary of the absolute top of the program memory. |
| 3198 | ByteArray | 20 | `rgbSubStack` | **Subroutine Call Stack:** A small execution cache storing up to 10 nested 16-bit return addresses for nested subroutines (`XEQ`). |
| 3218 | Word | 2 | `wFlagsExt` | **Extended System Flags:** Bitmask mapping the status of external calculator behaviors (Fraction modes, Equation flags, Base-N states). |
| 3220 | Word | 2 | `wFlagsUser` | **User Flags (0-11):** Direct bit-level mirror of the 12 programmable flags accessible via the `FLAGS` menu. |
| 3222 | ByteArray | 227 | `rgbPrgCtrlPad` | Internal execution pipeline buffer and execution cache utilized by the interpreter engine. |
| 3449 | ByteArray | 312 | `rgbLabelIndex` | **Label Lookup Table (A-Z):** A collection of 26 static 12-byte blocks indexing labels A to Z. Each block contains the 1-byte Label ID, cached string references (such as `"W036"`/`"W037"`), and the 16-bit code target pointer. |
| 3761 | Word | 2 | `wLstPrgStep` | **Last Program Line Counter:** Tracks the total line count and current line-number display offset used by the PRGM editor. |
| 3763 | C-String | 41 | `szLstLitter` | **Expression Cache / Last Literal:** Temporary buffer holding the last entered EQN string or typed numerical literal before compilation. |
| 3804 | Word | 2 | `wChecksumCtrl`| **Program Area Checksum:** Pre-calculated internal control sum to verify memory integrity across the code segments. |

## Code and Data Segment (Dynamic RAM Pool)

This massive memory block represents the volatile RAM area of the emulated SunPlus micro-controller, wrapped between two framing control words (`wStartId` and `wEndId`). The HP 35s manages its entire user-accessible memory (maximum of 30,192 bytes) within a shared, dynamic arena where data and code grow toward each other from opposite ends.

### The Collision-Course Memory Architecture

To optimize memory management, the SunPlus firmware employs a dual-pointer approach:
1. **The Data Segment (Heap):** Grows **forward** (ascending memory addresses) starting precisely at offset `19500d`. The 16-bit allocation pointer at address `0x0774` tracks the head of this chain, which dynamically stores 35-byte items (Real numbers, Complex numbers, Vectors, and ASCII Equations/Literals).
2. **The Code Segment (Stack-like):** Grows **backward** (descending memory addresses) starting from the absolute end of the memory block. The pointer to the very first entered program instruction is anchored at `0x7FFB`. 

The system triggers an `INSUFFICIENT MEMORY` error the exact moment the forward-growing data items collide with the backward-growing 3-byte program opcodes.

| Offset | Data Type | Size | Name | Content / Description |
| :--- | :--- | :--- | :--- | :--- |
| 17592 | Word | 2 | `wStartId` | Section Start Marker: Always `0x003A` (Little-Endian: `3A 00`). |
| 17594 | ByteArray | 1906 | `rgbHeapCtrlRegs`| **Heap Control & Allocation Maps:** System-level pointers, allocation bitmasks, and base address tables used by the memory manager to route memory requests. |
| 19500 | ByteArray | 30858 | `rgbDynamicRamPool`| **Shared Shared RAM:** The 30,192-byte core memory pool containing the forward-linked 35-byte data items from the bottom, and the backward-inserted 3-byte program opcodes from the top. |
| 50358 | Word | 2 | `wEndId` | Section End Marker: Always `0x3A00` (Little-Endian: `00 3A`). |

## Data Types & Item Structure

The data segment (starting at offset 19500d) manages all user data, including variables, equations, and constants, using a universal 35-byte item structure. The behavior of each slot is determined by a specific **Type Byte** (usually found at the beginning of the item header or data section).

### Supported Data Types (The Type-Byte)

| Type Byte | Data Type | Allocation | Description |
| :--- | :--- | :--- | :--- |
| `0x01` | Real Number | 1 Item (35 Bytes) | Stores a single real number (Variables A-Z, indirect registers) in an internal 8-byte decimal format (Packed BCD). |
| `0x02` | Complex Number | 2 Linked Items (70 Bytes) | Stores a complex number (Z = X + iY). The first item holds the Real part (X), and its `pNextAddr` pointer links directly to the second item holding the Imaginary part (Y). |
| `0x04` | String / EQN / Literal | 1 or more Items | Stores pure ASCII characters. Used for Equations (`EQN`) and program literals (e.g., `0.5`, `2.6`). Uses `byUsedLen` to parse the string. |
| `0x08` | Vector | 2 or 3 Linked Items | Stores 2D or 3D vectors. It chains up to three 35-byte items sequentially via the `pNextAddr` pointers to represent the X, Y, and Z components. |

### Memory Behavior

* **Variables (A-Z) and Statistics Registers:** These are statically or dynamically initialized as `0x01` (Real) or `0x02` (Complex) types depending on the value assigned to them.
* **Chaining:** For Complex Numbers and Vectors, the SunPlus firmware relies entirely on the 16-bit `pNextAddr` and `pPrevAddr` pointers to keep the multi-item structures grouped together in the RAM pool. If a complex variable is overwritten by a real number, the firmware updates the Type Byte to `0x01` and frees the linked imaginary item.

### Internal Number Representation (8-Byte Packed BCD)

When an item's type is set to Real Number (`0x01`), Complex Number (`0x02`), or Vector (`0x08`), the data payload is not stored as binary floats (such as IEEE 754). Instead, the SunPlus firmware utilizes an internal 8-byte (64-bit) **Packed BCD (Binary Coded Decimal)** floating-point representation. 

This approach processes each decimal digit within a 4-bit nibble, eliminating binary rounding errors and matching the physical calculator's mathematical precision bit for bit.

#### BCD Byte Layout

The 8 bytes of data are structured as follows:

| Byte | Field Name | Description |
| :--- | :--- | :--- |
| **Byte 0** | `bSignExp` | **Bit 7:** Sign of the number (`0` = Positive, `1` = Negative).<br>**Bit 6:** Sign of the exponent (`0` = Positive, `1` = Negative).<br>**Bit 5–4:** Unused / Reserved (always `0`).<br>**Bit 3–0:** Most significant digit (hundreds place) of the 3-digit exponent. |
| **Byte 1** | `bExponent` | Contains two packed BCD digits representing the tens and ones places of the exponent (supporting an overall exponent range from `-999` to `+999`). |
| **Byte 2** | `bMantissa1_2` | First two packed BCD digits of the mantissa. The very first digit represents the integer part before the decimal point (`X.YYYY...`), following a normalized format. |
| **Byte 3** | `bMantissa3_4` | Next two packed BCD digits of the mantissa. |
| **Byte 4** | `bMantissa5_6` | Next two packed BCD digits of the mantissa. |
| **Byte 5** | `bMantissa7_8` | Next two packed BCD digits of the mantissa. |
| **Byte 6** | `bMantissa9_10`| Next two packed BCD digits of the mantissa. |
| **Byte 7** | `bMantissa11_12`| Final two packed BCD digits of the mantissa. These act as internal guard digits to maintain calculation precision. |

#### Encoding Example

To represent the value **`-123.456`**, the calculator first converts it to its normalized scientific notation: 
\[-1.23456000000 \times 10^{+2}\]

This maps into the 8-byte memory block as:
`80 02 12 34 56 00 00 00`

* **Byte 0 (`0x80`):** Binary `1000 0000` → Negative number, positive exponent, hundreds digit of exponent is `0`.
* **Byte 1 (`0x02`):** Remaining exponent digits are `02` (Total Exponent = +2).
* **Bytes 2–7 (`12 34 56 00 00 00`):** The packed BCD mantissa digits, parsed directly as `1.23456000000`.

### Real Number Item

When a variable (A-Z) or an indirect register contains a real number, it does not use ASCII text. Instead, the 35-byte slot is structured as follows:

| Offset | Data Type | Size | Name | Content |
| :--- | :--- | :--- | :--- | :--- |
| 0 | Word | 2 | wItemLen | Total length of the item (always 35 bytes / `0x0023`) |
| 2 | Byte | 1 | bItemType | Type Indicator: `0x01` for Real Number |
| 3 | ByteArray | 8 | rgbBcdData | Internal 8-byte floating-point decimal representation (Packed BCD) |
| 11 | ByteArray | 20 | rgbReserved | Unused bytes, padded with zeros (`0x00`) |
| 31 | Word | 2 | wStartOffset | Start offset address (usually `0x0003`) |
| 33 | Word | 2 | pNextAddr | Pointer to the next variable/item or 0 |

### Complex Number Item (Type: `0x02`)

Complex numbers (Z = X + iY) are stored using two separate 35-byte slots linked together in the RAM pool. The first slot represents the **Real Part (X)**, and its `pNextAddr` pointer points directly to the second slot, which represents the **Imaginary Part (Y)**.

Both items share identical tracking structures but contain different data payloads.

#### 1. Real Part Item (First Slot)

| Offset | Data Type | Size | Name | Content |
| :--- | :--- | :--- | :--- | :--- |
| 0 | Word | 2 | wItemLen | Total length of the item (always 35 bytes / `0x0023`) |
| 2 | Byte | 1 | bItemType | Type Indicator: `0x02` for Complex Number |
| 3 | ByteArray | 8 | rgbBcdReal | Internal 8-byte floating-point decimal representation of the **Real Part (X)** |
| 11 | ByteArray | 20 | rgbReserved | Unused bytes, padded with zeros (`0x00`) |
| 31 | Word | 2 | wStartOffset | Start offset address (usually `0x0003`) |
| 33 | Word | 2 | pNextAddr | **Pointer to the Imaginary Part Item** (cannot be 0) |

#### 2. Imaginary Part Item (Second Slot)

| Offset | Data Type | Size | Name | Content |
| :--- | :--- | :--- | :--- | :--- |
| 0 | Word | 2 | wItemLen | Total length of the item (always 35 bytes / `0x0023`) |
| 2 | Byte | 1 | bItemType | Type Indicator: `0x02` for Complex Number |
| 3 | ByteArray | 8 | rgbBcdImag | Internal 8-byte floating-point decimal representation of the **Imaginary Part (Y)** |
| 11 | ByteArray | 20 | rgbReserved | Unused bytes, padded with zeros (`0x00`) |
| 31 | Word | 2 | wStartOffset | Start offset address (usually `0x0003`) |
| 33 | Word | 2 | pNextAddr | Pointer to the next global variable/item or 0 if it is the end of the chain |

### String / EQN / Literal Item (Type: `0x04`)

This item type switches the SunPlus firmware from decimal BCD parsing to pure **ASCII text interpretation**. It is universally used for Equations (`EQN`), Alpha strings, and program literals (constant values hardcoded inside the code segment, such as `0.5`, `2.6`, etc.).

If a text string or equation exceeds the byte capacity of a single slot, the firmware automatically chains additional slots using **Extension Items**.

#### 1. Startup Item (Main Slot)

The first slot contains the item header and has a text capacity of exactly 27 characters.

| Offset | Data Type | Size | Name | Content / Description |
| :--- | :--- | :--- | :--- | :--- |
| 0 | Word | 2 | wItemLen | Total length of the item (always 35 bytes / `0x0023`) |
| 2 | Byte | 1 | bItemType | Type Indicator: `0x04` for String / EQN / Literal |
| 3 | ByteArray | 27 | rgbItemData | Equation/Expression payload stored as **pure ASCII text**. Unused trailing bytes are padded with spaces (`0x20`). |
| 30 | Byte | 1 | byUsedLen | Number of actual used text bytes within this specific slot. |
| 31 | Word | 2 | wStartOffset | Start offset address (always `0x0003`) |
| 33 | Word | 2 | pNextAddr | **Pointer to the next slot**. Points to an *Extension Item* if the text continues, or to the next global memory item. Relies on Little-Endian. |

#### 2. Extension Item (Continuation Slot)

When a text continues into an Extension Item, the firmware drops the `wItemLen` and `bItemType` header fields to maximize text capacity, allowing up to 30 characters in this slot.

| Offset | Data Type | Size | Name | Content / Description |
| :--- | :--- | :--- | :--- | :--- |
| 0 | ByteArray | 30 | rgbItemData | Continuation of the Equation/Expression ASCII text payload. |
| 30 | Byte | 1 | byUsedLen | Number of actual used text bytes within this extension slot. |
| 31 | Word | 2 | pPrevAddr | Pointer to the previous entry (the Startup Item or the prior Extension Item). |
| 33 | Word | 2 | pNextAddr | Pointer to the next Extension Item, the next global memory item, or `0x0000` if it is the end of the memory chain. |

### Vector Item (Type: `0x08`)

Vectors are stored by chaining either two slots (for 2D vectors: [X, Y]) or three slots (for 3D vectors: [X, Y, Z]) together in the RAM pool. Each component occupies its own 35-byte item and is sequentially linked via the pointer fields.

#### 1. X-Component Item (First Slot)

| Offset | Data Type | Size | Name | Content |
| :--- | :--- | :--- | :--- | :--- |
| 0 | Word | 2 | wItemLen | Total length of the item (always 35 bytes / `0x0023`) |
| 2 | Byte | 1 | bItemType | Type Indicator: `0x08` for Vector |
| 3 | ByteArray | 8 | rgbBcdX | Internal 8-byte floating-point decimal representation of the **X component** |
| 11 | ByteArray | 20 | rgbReserved | Unused bytes, padded with zeros (`0x00`) |
| 31 | Word | 2 | wStartOffset | Start offset address (usually `0x0003`) |
| 33 | Word | 2 | pNextAddr | **Pointer to the Y-Component Item** (cannot be 0) |

#### 2. Y-Component Item (Second Slot)

| Offset | Data Type | Size | Name | Content |
| :--- | :--- | :--- | :--- | :--- |
| 0 | Word | 2 | wItemLen | Total length of the item (always 35 bytes / `0x0023`) |
| 2 | Byte | 1 | bItemType | Type Indicator: `0x08` for Vector |
| 3 | ByteArray | 8 | rgbBcdY | Internal 8-byte floating-point decimal representation of the **Y component** |
| 11 | ByteArray | 20 | rgbReserved | Unused bytes, padded with zeros (`0x00`) |
| 31 | Word | 2 | wStartOffset | Start offset address (usually `0x0003`) |
| 33 | Word | 2 | pNextAddr | **Pointer to the Z-Component Item** (if 3D) or pointer to the next global variable / 0 (if 2D) |

#### 3. Z-Component Item (Third Slot - 3D Vectors only)

| Offset | Data Type | Size | Name | Content |
| :--- | :--- | :--- | :--- | :--- |
| 0 | Word | 2 | wItemLen | Total length of the item (always 35 bytes / `0x0023`) |
| 2 | Byte | 1 | bItemType | Type Indicator: `0x08` for Vector |
| 3 | ByteArray | 8 | rgbBcdZ | Internal 8-byte floating-point decimal representation of the **Z component** |
| 11 | ByteArray | 20 | rgbReserved | Unused bytes, padded with zeros (`0x00`) |
| 31 | Word | 2 | wStartOffset | Start offset address (usually `0x0003`) |
| 33 | Word | 2 | pNextAddr | Pointer to the next global variable/item or 0 if it is the end of the chain |


## Open Issues and Conflicts

### Label 26 Offset

The first two label entries imply 3-byte records. A continuous 26-entry table would place entry 26 at offset 3524, while older analysis recorded it at 3605.

Required evidence:

- A state with only `LBL A`
- A state with only `LBL B`
- A state with only `LBL Z`
- A state with several labels entered in different orders

### Program-Control Range 3761 to 4018

The previously recorded size at offset 3761 and the subsequent field offsets cannot all describe non-overlapping fields.

The strings at 3912, 4011, and 4018 remain documented. Their exact surrounding field boundaries require revalidation.

### Timer Semantics

Four timer words have been identified:

```text
wTimer1 at 172
wTimer2 at 2676
wTimer3 at 2678
wTimer4 at 5168
```

The documented elapsed-time meanings are retained. Their exact update conditions, units, and relationships should be captured with save files made after controlled on/off and reset operations.

## Display Cache Mapping

The 96-byte region at offset 2680 is display-related. A complete bit-to-pixel or bit-to-segment map has not yet been included.

## Numeric Edge Cases

The packed-BCD layout is retained. Additional states should cover zero, negative zero if representable, exponent limits, rounding boundaries, overflow, and underflow.

## Links

## Checksums and Program Encoding

- [HP33S Checksum](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv016.cgi?read=93972)
- [HP 35s Checksum Explained](https://www.hpmuseum.org/forum/thread-3041-post-26925.html)
- [HP-33s Keystroke Encoding and Checksums](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv016.cgi?read=94346)

## Hardware and Disassembly

- [Internal View of the HP 35s](http://www.finetune.jp/~lyuka/interests/calc/hp35s/)
- [35s Modification](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv019.cgi?read=166055#166055)
- [HP35S Disassembling ROM](https://www.hpmuseum.org/forum/archive/index.php?thread-3157.html)
- [HP35S Assembly Methods](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv017.cgi?read=124908)

## Sunplus and Generalplus Architecture

- [SunPlus 8502](http://forum.6502.org/viewtopic.php?f=3&t=2230)
- [SunPlus Functional Description](http://forum.6502.org/download/file.php?id=4638&mode=view)
- [GPLB31A Datasheet](https://web.archive.org/web/20191122044901/https://www.generalplus.com/doc/ds/GPLB31AV14_ds.pdf)
- [GPLB3x Programming Guide](http://www.dmitry.gr/images/pixter-GPLB3x_ProgrammingGuide.pdf)
- [Generalplus FortisIDE and Support](http://www.generalplus.com/1LVlangLNxxSVyySNservice_n_support_d)

## Related Information

- [Hungarian Notation](https://en.wikipedia.org/wiki/Hungarian_notation)
- [HP 35s - No Firmware Update](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv021.cgi?read=218334)
- [HP 35s Discussion](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv021.cgi?read=230075)


## Disclaimer

This document describes an independently reverse-engineered emulator state-file format.

Field names are descriptive names used by this documentation. They do not imply access to the original emulator source code.

HP, Sunplus, Generalplus, SPLB31A, GPLB31A, and other product names belong to their respective owners.
