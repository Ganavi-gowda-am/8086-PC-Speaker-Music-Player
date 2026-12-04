# 8086 PC Speaker Music Player (`songnew.com`)

A bare-metal 8086 Assembly Language Program (ALP) written in **NASM** that generates monophonic melodies through the legacy IBM PC speaker using direct port I/O programming of the **Intel 8253/8254 Programmable Interval Timer (PIT)** and **8255 Programmable Peripheral Interface (PPI)**.

---

## Features
* **Direct Hardware Register Control:** Configures 8253 PIT Channel 2 in Mode 3 (Square Wave Generator) and gates the audio signal via 8255 Port B (`61h`).
* **Frequency Divisor Synthesis:** Converts musical pitches ($f_{\text{note}}$) into 16-bit countdown divisors derived from the PIT's $1.193182\text{ MHz}$ oscillator clock.
* **Memory-Based Note & Rest Sequencing:** Reads 16-bit `[Divisor, Duration]` word pairs sequentially from memory, supporting silent rests (`Divisor = 1`) for staccato note articulation and a null (`0`) end-of-song terminator.
* **CPU-Independent Tempo Control:** Uses BIOS Interrupt `1Ah` ($18.2\text{ Hz}$ system timer tick, $\approx 54.9\text{ ms}$ per tick) so playback speed stays consistent across real hardware and DOS emulators.

---

## Hardware Architecture & Port Map

| I/O Port | Chip / Register | Function |
| :--- | :--- | :--- |
| **`43h`** | 8253 PIT Control Word | Written with `0B6h` (`10110110b`) to select Counter 2, LSB-then-MSB write order, and Mode 3 square-wave output. |
| **`42h`** | 8253 PIT Counter 2 | Receives the 16-bit frequency divisor sequentially (Low Byte first, followed by High Byte). |
| **`61h`** | 8255 PPI Port B | Bit `0` enables the Timer 2 gate; Bit `1` routes the square-wave output to the PC speaker. |

### Frequency Divisor Formula
$$\text{Divisor} = \left\lfloor \frac{1,193,182\text{ Hz}}{f_{\text{note}}} \right\rfloor$$

---

## Project Structure

```text
├── songnew.asm       # Complete NASM source code (includes Super Mario Bros. intro)
├── songnew.com       # Compiled flat 16-bit DOS executable
└── README.md         # Project documentation
```

---

## Build & Run Instructions

### 1. Assemble with NASM
Compile `songnew.asm` into a flat 16-bit `.COM` binary:
```bash
nasm -f bin songnew.asm -o songnew.com
```

### 2. Run in DOSBox / Browser Emulator (JS-DOS)
1. Open **DOSBox** locally or load a web-based DOS emulator (**JS-DOS** / **DOSBox-X Web**).
2. Click inside the emulator window so your browser unlocks Web Audio output.
3. Run the executable:
   ```dos
   SONGNEW.COM
   ```

---

## Customizing the Melody

Edit the `MELODY` table at the bottom of `songnew.asm` using `[Divisor, Ticks]` pairs:

```nasm
MELODY:
    DW 4560, 8      ; C4 (261.63 Hz) for 8 ticks (~440 ms)
    DW 1, 2         ; Silent rest for 2 ticks (~110 ms)
    DW 3619, 8      ; E4 (329.63 Hz) for 8 ticks (~440 ms)
    DW 3043, 16     ; G4 (392.00 Hz) for 16 ticks (~880 ms)
    DW 0            ; End-of-song marker
```
