# 8086 PC Speaker Music Player

A low-level 8086 Assembly Language Program (ALP) that generates monophonic musical melodies through the legacy IBM PC speaker using direct port I/O programming of the **Intel 8253/8254 Programmable Interval Timer (PIT)** and **8255 Programmable Peripheral Interface (PPI)**.

## Overview

Rather than relying on high-level sound APIs or software delay loops, this project interacts directly with system timer hardware and BIOS clock interrupts to achieve consistent pitch accuracy and CPU-speed-independent tempo control.

### Key Features
* **Direct Hardware Control:** Configures 8253 PIT Channel 2 in Mode 3 (Square Wave Generator) and gates the audio signal via 8255 Port B (`61h`).
* **Frequency Divisor Calculation:** Translates musical note frequencies ($f_{\text{note}}$) into 16-bit countdown divisors from the PIT's $1.193182\text{ MHz}$ base clock.
* **Memory-Based Sequencing:** Reads variable-length `[Divisor, Duration]` word pairs from memory until encountering a null (`0`) terminator.
* **Hardware-Timed Tempo:** Uses BIOS Interrupt `1Ah` ($18.2\text{ Hz}$ system timer tick, $\approx 54.9\text{ ms}$ resolution) for consistent note durations across emulators and real hardware.

---

## Hardware Architecture & I/O Map

| I/O Port | Hardware Register | Role in Audio Generation |
| :--- | :--- | :--- |
| **`43h`** | 8253 PIT Control Word | Loaded with `0B6h` (`10110110b`) to select Counter 2, LSB+MSB write order, and Mode 3 square-wave output. |
| **`42h`** | 8253 PIT Counter 2 | Accepts the 16-bit frequency divisor sequentially (Low Byte first, followed by High Byte). |
| **`61h`** | 8255 PPI Port B | Bit `0` enables the Timer 2 gate; Bit `1` routes the square wave to the PC speaker transistor. |

### Frequency Divisor Formula
$$\text{Divisor} = \left\lfloor \frac{1,193,182\text{ Hz}}{f_{\text{note}}} \right\rfloor$$

---

## How to Build & Run

### Option 1: Online in Browser (No Installation Required)
1. Assemble `src/main_nasm.asm` using an online NASM assembler into a flat `.COM` binary:
   ```bash
   nasm -f bin src/main_nasm.asm -o music.com
   ```
2. Load `music.com` into a WebAssembly DOS emulator (**JS-DOS** or **DOSBox-X Web**).
3. Click inside the browser canvas to unlock Web Audio and execute `MUSIC.COM`.

### Option 2: Local DOSBox with MASM / TASM
1. Mount the project directory in DOSBox:
   ```dos
   MOUNT C C:\path\to\8086-pc-speaker-music-player
   C:
   ```
2. Assemble and link:
   ```dos
   MASM src\main.asm;
   LINK main.obj;
   MAIN.EXE
   ```

---

## Adding Custom Melodies

Define a sequence of 16-bit word pairs (`DW Divisor, Ticks`) in the `.DATA` segment and terminate the array with `0`:

```assembly
MELODY  DW 4560, 8      ; C4 (261.63 Hz) for 8 ticks (~440 ms)
        DW 3619, 8      ; E4 (329.63 Hz) for 8 ticks (~440 ms)
        DW 3043, 16     ; G4 (392.00 Hz) for 16 ticks (~880 ms)
        DW 0            ; End of song
```
