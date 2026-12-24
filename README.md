<h1 align="center">8085 Training Kit · Practice Simulator</h1>

<p align="center">
  Key in hex codes, run programs and read memory and registers on a seven segment display.<br>
  The same way you do on the 8085 trainer kit in the lab.
</p>

<p align="center">
  <img alt="Single HTML file" src="https://img.shields.io/badge/HTML5-single%20file-e34f26?logo=html5&logoColor=white">
  <img alt="No install" src="https://img.shields.io/badge/install-none-4a2c6f">
  <img alt="39 lab programs" src="https://img.shields.io/badge/lab%20programs-39-c2185b">
  <img alt="Day and night themes" src="https://img.shields.io/badge/themes-day%20%26%20night-1e1b4b">
  <img alt="Keeps your work" src="https://img.shields.io/badge/refresh-keeps%20your%20work-0e7490">
</p>

<p align="center">
  <a href="https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/"><img alt="Open the live simulator" src="https://img.shields.io/badge/live%20simulator-open%20it-2e7d32?style=for-the-badge&logo=github"></a><br>
  <a href="https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/">https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/</a>
</p>

<p align="center">
  <a href="https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/version1/"><img alt="Open Version 1" src="https://img.shields.io/badge/version%201-open%20it-4a2c6f?style=for-the-badge&logo=github"></a>
  <a href="https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/version2/"><img alt="Open Version 2" src="https://img.shields.io/badge/version%202-open%20it-2e7d32?style=for-the-badge&logo=github"></a>
  <a href="https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/version3/"><img alt="Open Version 3" src="https://img.shields.io/badge/version%203-open%20it-0e7490?style=for-the-badge&logo=github"></a>
</p>

---

## Contents

- [About](#about)
- [Features](#features)
- [Quick start](#quick-start)
- [Versions](#versions)
- [Found a problem?](#found-a-problem)
- [Using the kit :-](#using-the-kit)
  - [A. Enter and run the program.](#a-enter-and-run-the-program)
  - [B. Memory address check.](#b-memory-address-check)
  - [C. Register check.](#c-register-check)
  - [D. Key in hex codes from the Hex codes tab.](#d-key-in-hex-codes-from-the-hex-codes-tab)
  - [E. Copy (MOV) or compare (COMP) a block of memory.](#e-copy-mov-or-compare-comp-a-block-of-memory) (Version 2 and 3)
  - [F. Save (SO/P) or load (SI/P) a program as a file.](#f-save-sop-or-load-sip-a-program-as-a-file) (Version 2 and 3)
  - [G. Run your own program with a USER key.](#g-run-your-own-program-with-a-user-key) (Version 2 and 3)
  - [H. Write a program in the Assembler.](#h-write-a-program-in-the-assembler) (Version 3)
  - [Flow summary.](#flow-summary)
  - [Worked example: store 97H in register C.](#worked-example-store-97h-in-register-c)
  - [What the display shows.](#what-the-display-shows)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [The six tabs](#the-six-tabs) :-
  - [How to use](#how-to-use)
  - [Inside the 8085](#inside-the-8085)
  - [Hex codes](#hex-codes)
  - [Assembler](#assembler)
  - [Lab programs](#lab-programs)
  - [Information](#information)
- [Lab programs](#lab-programs-1)
- [Hex codes of all 246 instructions](#hex-codes-of-all-246-instructions)
- [How the simulator behaves](#how-the-simulator-behaves)
  - [Your work is kept](#your-work-is-kept)
- [Keys on the kit](#keys-on-the-kit)
- [Device information](#device-information)
- [Day and night, glows and effects](#day-and-night-glows-and-effects)
- [Phones, tablets and desktops](#phones-tablets-and-desktops)
- [Browser support](#browser-support)
- [Live site](#live-site)
- [Files](#files)
- [How it was tested](#how-it-was-tested)
- [Roadmap](#roadmap)

---

## About

This is a practice simulator of an **8085 based microprocessor trainer kit** (model LGS85L: The wooden-case kit with a
green circuit board, a red 8-digit LED display and a 28-key keypad). It was built for practising
**8085 assembly language programming** for the lab. You press the same keys in the same order as on the lab kit and see the
same prompts on the display, so the steps you practise here are the steps you use in the lab.

Everything runs in your browser from one HTML file. Nothing is downloaded and nothing is sent anywhere.

## Features

| | |
|---|---|
| 🧰 **Realistic kit** | Wooden case, circuit board, 8-digit seven-segment display and the 28-key layout of the lab kit, with key press and display effects. |
| ⌨️ **Monitor like the lab kit** | `SUB` to examine and change memory or registers, `EXE` to run at full speed or one step at a time, `RST`, `ESC`, `PREV`, `ENTER`. |
| 🧩 **Every key works** (Version 2 and 3) | `MOV` copies a block of memory, `COMP` compares two blocks, `SO/P` saves a program as a `.hex` file and `SI/P` loads one and the two `USER` keys run your own programs. |
| 🧠 **Full 8085 CPU** | All 246 instructions with exact flags (S, Z, AC, P, CY), including `DAA`, the stack, calls and returns. |
| 🔍 **Inside the 8085** | Live registers, flags, flag byte, `M` and the register pairs, plus a memory table of 8 rows × 16 bytes you can move through from 0000H to FFFFH. |
| 🟥 **What changed** | Yellow marks the PC, red marks every register, flag and byte the last run changed, changed values glow for a moment. |
| 🔢 **Hex codes** | All 246 instructions with their hex code and length, search with suggestions, a short explanation of each, sorting and **⤵ Hex Code into the kit** to type a code straight into the kit. |
| ✍️ **Assembler** (Version 3) | Type assembly language like `MVI A,42H` and see the address and hex code of every line. A mistake shows its line and how to fix it, **⤵ Load into the kit** puts the program in memory and **Output** shows where the answer is stored and its value after the run. |
| 📚 **39 lab programs** | Hex codes, the exact keys to press, expected output, **Check my work** and **Fill memory for me**. |
| 💾 **Keeps your work** | After a refresh you are back on the same tab, lab program and memory view, with your memory and registers. |
| 🌗 **Day and night** | An animated sun and moon switch in the header. The page remembers your choice. |
| ✨ **Friendly effects** | The tab panel's border glows and pulses on every tab switch, the active tab's underline slides across, buttons glow on hover and focus and light runs to the byte you point at in the memory table. |
| 📱 **Any screen** | Phone, tablet and desktop, touch and mouse, full keyboard control. On a large screen the kit stays in view while you scroll. |
| ⚡ **Fast** | About 1 ms per key press, programs run up to 60,000 instructions per frame. |

## Quick start

1. Open the live simulator: **[https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/](https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/)**. It works on computers, tablets and phones.
2. To use it without internet, download [`index.html`](index.html) from this repository and open it in a current version of
   Chrome, Edge, Brave, Firefox or Safari (see [Browser support](#browser-support)).

There is nothing to install.

> TIP :--<br>
> On a computer you can type instead of clicking: hex digits go straight to the kit, <kbd>Enter</kbd> is the kit's ENTER
> and <kbd>Esc</kbd> is ESC. While the kit shows an address or a register, <kbd>→</kbd> and <kbd>←</kbd> step forward and back
> like ENTER and PREV. See [Keyboard shortcuts](#keyboard-shortcuts).

## Versions

| Version | What's new | Open online | Download |
|---|---|---|---|
| **1.0** | The kit and its monitor, 39 lab programs with **Check my work**, the Hex codes tab, Inside the 8085, day and night themes, keyboard shortcuts. | [Version 1](https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/version1/) | [index.html](version1/index.html) |
| **2.0** | Every key works: `MOV` copies and `COMP` compares blocks of memory, `SO/P` saves and `SI/P` loads programs as `.hex` files and the two `USER` keys run your own programs. | [Version 2](https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/version2/) | [index.html](version2/index.html) |
| **3.0** | The **Assembler** tab: type assembly language, get the hex codes, load them into the kit and see where the answer is stored. Softer colours by day, shaded table rows and `ANA` and `ANI` now always set the AC flag. | [Version 3](https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/version3/) | [index.html](version3/index.html) |

The main link **[https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/](https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/)** opens the latest version (Version 3). Each version also keeps its own link. On every page, **⇄ Visit other versions** at the end of the Information tab opens the other versions.

This one guide covers all three versions. Where they differ it says **Version 1**, **Version 2** or **Version 3**.

## Found a problem?

Use **⚑ Report a problem** at the end of the Information tab or [open an issue](https://github.com/MdRajaulKarim/8085-Trainer-Kit-Simulator/issues).

## Using the kit

These are the same steps as the **How to use** tab. Keys are shown as <kbd>KEY</kbd>, what the display shows as `text` and
what you type in *italics*.

### A. Enter and run the program

1. <kbd>RST</kbd>
2. <kbd>SUB</kbd> → <kbd>Enter</kbd> → `Memory?`
3. <kbd>Enter</kbd> → `Addr`
4. Key in the hex codes at their memory locations → <kbd>ENTER</kbd>
5. <kbd>ESC</kbd> → <kbd>EXE</kbd> → <kbd>Enter</kbd> → `FULL?` → <kbd>Enter</kbd> → `Addr`
6. Enter the starting address of your program → <kbd>ENTER</kbd> → `Command`

### B. Memory address check

1. Complete **A** (steps 1–6)
2. <kbd>RST</kbd> → <kbd>SUB</kbd> → <kbd>Enter</kbd> → `Memory?` → <kbd>Enter</kbd> → `Addr`
3. Enter the memory locations to view their contents.

### C. Register check

1. Complete **A** (steps 1–6)
2. <kbd>RST</kbd> → <kbd>SUB</kbd> → <kbd>Enter</kbd> → <kbd>Any key</kbd> → `Reg?` → <kbd>Enter</kbd>
3. <kbd>Enter</kbd> → register contents are displayed

### D. Key in hex codes from the Hex codes tab

1. On the kit: <kbd>RST</kbd> → <kbd>SUB</kbd> → <kbd>Enter</kbd> → `Memory?` → <kbd>Enter</kbd> → `Addr` → *start address* → <kbd>Enter</kbd>
2. Open the **Hex codes** tab and search by name, hex code or what it does: *MVI A*, *3E* or *jump if zero* → pick a suggestion
3. Point at (or tap) an instruction to see what it does. **▲▼** beside **Hex** or **Instruction** sorts the table
4. **⤵ Hex Code into the kit** (on a phone **⤵ Hex in**) → the hex code is stored and the kit moves to the next address
5. A 2- or 3-byte instruction: key in its data on the kit → *data* → <kbd>Enter</kbd> (two bytes: low byte first)
6. Repeat 2–5 for every instruction, then run the program as in **A** (steps 5–6)

### E. Copy (MOV) or compare (COMP) a block of memory

**Version 2 and 3.**

1. <kbd>RST</kbd> → <kbd>MOV</kbd> → `StArt ?` → *start address* → <kbd>Enter</kbd>
2. `End  ?` → *end address* → <kbd>Enter</kbd>
3. `dESt ?` → *destination address* → <kbd>Enter</kbd> → `donE`: the block is copied
4. <kbd>COMP</kbd> asks the same, with `2nd  ?` for the second block: `SAME` or each difference: <kbd>Enter</kbd> shows the other block's byte, <kbd>Enter</kbd> again the next difference, then `End`

### F. Save (SO/P) or load (SI/P) a program as a file

**Version 2 and 3.**

1. <kbd>RST</kbd> → <kbd>SO/P</kbd> → `StArt ?` → *start address* → <kbd>Enter</kbd> → `End  ?` → *end address* → <kbd>Enter</kbd>
2. `donE`: the bytes are saved as a .hex file (Intel HEX) in your downloads
3. <kbd>RST</kbd> → <kbd>SI/P</kbd> → `LoAd` → choose a .hex file → `donE`: the bytes are back in memory

### G. Run your own program with a USER key

**Version 2 and 3.**

1. <kbd>RST</kbd> → <kbd>USER</kbd> → `U1  Addr` → *address of your program* → <kbd>Enter</kbd>: it runs and the key remembers the address.
2. Next time: <kbd>USER</kbd> → `U1  9000` → <kbd>Enter</kbd> runs it again. Type a new address to change it.
3. The second <kbd>USER</kbd> key works the same way with its own address (`U2`).

### H. Write a program in the Assembler

**Version 3 only.**

1. Open the **Assembler** tab and type one instruction on each line, like *MVI A,42H* (hex numbers end with **H**).
2. **Programming details** shows the addresses and hex codes as you type. A mistake shows its line and how to fix it.
3. **⤵ Load into the kit** → `Command` → <kbd>EXE</kbd> → <kbd>Enter</kbd> → <kbd>Enter</kbd> → *start address* → <kbd>Enter</kbd>
4. **Output** shows where the answer is stored and its value after the run.

### Flow summary

| Flow | Keys |
|---|---|
| **Memory** | <kbd>RST</kbd> → <kbd>SUB</kbd> → <kbd>Enter</kbd> → <kbd>Enter</kbd> → *hex codes* → <kbd>Enter</kbd> → <kbd>ESC</kbd> → <kbd>EXE</kbd> → <kbd>Enter</kbd> → <kbd>Enter</kbd> → *start address* → <kbd>Enter</kbd> → <kbd>RST</kbd> → <kbd>SUB</kbd> → <kbd>Enter</kbd> → <kbd>Enter</kbd> → *memory location* |
| **Register** | <kbd>RST</kbd> → <kbd>SUB</kbd> → <kbd>Enter</kbd> → <kbd>Enter</kbd> → *hex codes* → <kbd>Enter</kbd> → <kbd>ESC</kbd> → <kbd>EXE</kbd> → <kbd>Enter</kbd> → <kbd>Enter</kbd> → *start address* → <kbd>Enter</kbd> → <kbd>RST</kbd> → <kbd>SUB</kbd> → <kbd>Enter</kbd> → <kbd>Any key</kbd> → <kbd>Enter</kbd> → <kbd>Enter</kbd> |
| **Hex codes** | <kbd>RST</kbd> → <kbd>SUB</kbd> → <kbd>Enter</kbd> → <kbd>Enter</kbd> → *start address* → <kbd>Enter</kbd> → **⤵** → *data, if any* → <kbd>Enter</kbd> → <kbd>ESC</kbd> → <kbd>EXE</kbd> → <kbd>Enter</kbd> → <kbd>Enter</kbd> → *start address* → <kbd>Enter</kbd> |

### Worked example: store 97H in register C

| Address | Hex | Instruction |
|---|---|---|
| 8000 | 0E | `MVI C,97H` |
| 8001 | 97 | |
| 8002 | 76 | `HLT` |

1. Enter the program:
   <kbd>RST</kbd> <kbd>SUB</kbd> <kbd>ENTER</kbd> <kbd>ENTER</kbd> <kbd>8</kbd><kbd>0</kbd><kbd>0</kbd><kbd>0</kbd> <kbd>ENTER</kbd>
   <kbd>0</kbd><kbd>E</kbd> <kbd>ENTER</kbd> <kbd>9</kbd><kbd>7</kbd> <kbd>ENTER</kbd> <kbd>7</kbd><kbd>6</kbd> <kbd>ENTER</kbd> <kbd>ESC</kbd>
2. Run it:
   <kbd>EXE</kbd> <kbd>ENTER</kbd> <kbd>ENTER</kbd> <kbd>8</kbd><kbd>0</kbd><kbd>0</kbd><kbd>0</kbd> <kbd>ENTER</kbd>
3. Read register C:
   <kbd>RST</kbd> <kbd>SUB</kbd> <kbd>ENTER</kbd> <kbd>Any key</kbd> <kbd>ENTER</kbd> → `A:    00`, <kbd>ENTER</kbd> → `b:    00`, <kbd>ENTER</kbd> → `C:    97`

>  NOTE :--<br>
> In the simulator the registers can be read after any ending: `HLT` (76), `RST 1` (CF) or any other `RST`.
> If your lab kit does not show the registers after `HLT`, end the program with **CF** (RST 1) in place of **76**.

### What the display shows

| Display | Meaning | What to press next | Version |
|---|---|---|---|
| `CoMMAnd:` | Ready for a command | <kbd>SUB</kbd> or <kbd>EXE</kbd> | All |
| `SubSt ?` | Substitute (examine or change) | <kbd>ENTER</kbd> | All |
| `MEMory?` | Work with memory | <kbd>ENTER</kbd> or any other key for registers (`rEG ?`) | All |
| `rEG ?` | Work with registers | <kbd>ENTER</kbd> or any other key back to `MEMory?` | All |
| `Addr` | Type an address | hex digits, then <kbd>ENTER</kbd> | All |
| `8000  3E` | An address and the byte stored there | type a new byte and <kbd>ENTER</kbd> to store it or just <kbd>ENTER</kbd> / <kbd>PREV</kbd> to move on or back (only <kbd>ENTER</kbd> stores) | All |
| `A:    42` | A register and its value (A, b, C, d, E, H, L, PSU, SP, PC) | type a new value and <kbd>ENTER</kbd> to store it or just <kbd>ENTER</kbd> / <kbd>PREV</kbd> to move on or back (only <kbd>ENTER</kbd> stores) | All |
| `Go ?` | Run a program | <kbd>ENTER</kbd> | All |
| `FuLL ?` / `SinGLE?` | Full speed or one step at a time (any digit switches) | <kbd>ENTER</kbd> | All |
| `StArt ?` · `End  ?` · `dESt ?` · `2nd  ?` | `MOV`, `COMP` or `SO/P` asks for an address (while you type: `St  8000`) | hex digits, then <kbd>ENTER</kbd> | 2, 3 |
| `donE` | `MOV` copied the block, `SO/P` saved the file or `SI/P` loaded it | carry on | 2, 3 |
| `SAME` | `COMP` found the two blocks equal | carry on | 2, 3 |
| `8005  3E` after `COMP` | A difference: the byte in the first block; the second block's byte has an extra dot; `End` after the last | <kbd>ENTER</kbd> next, <kbd>PREV</kbd> back | 2, 3 |
| `LoAd` | `SI/P`: choose a `.hex` file to load | pick the file | 2, 3 |
| `U1  Addr` / `U1  9000` | A `USER` key and the address it runs | type an address, then <kbd>ENTER</kbd> | 2, 3 |
| `Err` | An end address before the start or a file that is not Intel HEX | carry on or <kbd>ESC</kbd> | 2, 3 |
| `Err` | A key that is not simulated yet | carry on or <kbd>ESC</kbd> | 1 |
| `Err 08` | The program reached an unknown opcode (here 08H) | fix the program | All |

## Keyboard shortcuts

| Kit key | Keyboard |
|---|---|
| 0–9, A–F | <kbd>0</kbd>–<kbd>9</kbd>, <kbd>A</kbd>–<kbd>F</kbd>: small or capital letters, always entered as capitals |
| ENTER | <kbd>Enter</kbd> (in the memory or register view also <kbd>→</kbd>)  |
| ESC | <kbd>Esc</kbd> |
| SUB · EXE · RST · PREV | <kbd>S</kbd> · <kbd>X</kbd> (or <kbd>G</kbd>) · <kbd>R</kbd> · <kbd>P</kbd> (in the memory or register view also <kbd>←</kbd>) |
| MOV · COMP | <kbd>M</kbd> · <kbd>K</kbd> |
| SI/P · SO/P · USER · USER | <kbd>I</kbd> · <kbd>O</kbd> · <kbd>U</kbd> · <kbd>Y</kbd> |
| Hex codes search | <kbd>↑</kbd> <kbd>↓</kbd> move through the suggestions, <kbd>Enter</kbd> picks one, <kbd>Esc</kbd> closes them. Typing in the search box never presses the kit's keys |
| Fix a value | <kbd>Backspace</kbd> deletes the last digit; <kbd>Delete</kbd> clears the whole value (to 00 for a hex code or register). Both also work on a byte or register already stored, so you can rewrite an old program. Only <kbd>Enter</kbd> stores what you typed: <kbd>P</kbd> (PREV), <kbd>Esc</kbd> and <kbd>R</kbd> (RST) keep the old value |

- On a computer each keycap also shows its shortcut letter in its corner.
- A key held down presses once, like the real kit.
- <kbd>Tab</kbd> reaches every kit key and button; <kbd>Enter</kbd> or <kbd>Space</kbd> presses the one that has focus.

## The six tabs

### How to use
The operations as step cards (A, B, C and D for keying in codes from the Hex codes tab; Version 2 adds E, F and G for its new keys, Version 3 adds H for the Assembler), the flow summary (its keys light up one after another as it scrolls into view or
when you point at it) and the keyboard shortcuts.

### Inside the 8085

- **Registers:** Accumulator (A), B | C, D | E, H | L, SP | PC. A register you store on the keypad (SUB → ENTER → any key → ENTER)
  shows here at once.
- **Flags and others:** S, Z, AC, P, CY, the flag byte (shown as `PSU` on the kit), `M` = the byte at (HL) and the pairs BC, DE, HL.
- **Colour key:** yellow = PC, red = changed by the last run. A value you change yourself afterwards (on the keypad, with ⤵
  or **Fill memory for me**) is yours, so it is not marked. A value that changes glows for a moment.
- **Memory table:** 8 rows of 16 bytes; a byte's address is its row address plus its column (0 to F).
  - Click **Memory from**: the old address is selected, so just type the new one over it, then press **Show** (or <kbd>Enter</kbd>).
  - ◀ ▶ show the previous or next 8 rows (128 bytes), all the way from 0000H to FFFFH. Hold a button to keep going; it wraps
    around at the ends, like the kit.
  - Point at (or tap) a byte: light runs to it from its row address and its column digit and its address and value show
    below the table.
- **Clear all:** empties the RAM and resets every register and flag.

### Hex codes
All 246 instructions of the 8085 with their hex code and length in bytes (the list is below, under
[Hex codes of all 246 instructions](#hex-codes-of-all-246-instructions)).

- **Search:** type a name, a hex code or what it does, for example `MVI A`, `3E`, `jump if zero` or `carry`. Up to 8
  suggestions drop down and the table narrows to the matches. Pick one with the mouse or with <kbd>↑</kbd> <kbd>↓</kbd>
  <kbd>Enter</kbd> and its row lights up.
- **What it does:** point at (or tap) an instruction to see a short explanation and which flags it changes.
- **Sort:** click **Hex ▲▼** or **Instruction ▲▼** to sort by hex code or by name (A to Z); click again to reverse.
- **⤵ Hex Code into the kit** (on a phone **⤵ Hex in**): while the kit shows a memory address (SUB → ENTER → ENTER → address → ENTER), this button types that hex
  code on the kit's keys and stores it, then moves to the next address, ready for the data bytes.

### Assembler
**Version 3 only.** Type a program in assembly language and get its hex codes, without looking each one up in the hex code sheet.

- **Program:** one instruction on each line. Small letters become capitals by themselves; your notes after `;` stay as you
  type them. The button at the right of the box copies the program.
- **Numbers:** hex numbers end with `H` (`42H`, `FFH`, `8050H`). Without it a number is decimal.
- **Hex codes** work too: `CFH` for `RST 1`, `3E 42` for `MVI A,42H`, one byte or many on a line.
- **Labels and directives:** `LOOP: DCR C`, then `JNZ LOOP`; `ORG`, `DB`, `DW`, `DS`, `EQU` and `END` also work.
- **Programming details:** the address, hex code and instruction of every line as you type. A mistake shows its line and
  how to fix it.
- **⤵ Load into the kit:** presses RST and puts every byte into the kit's memory. It does not run the program; run it as in
  **H** (step 3).
- **Output:** where the program stores its answer and, after the run, the value there.
- **Examples:** open any of the 39 lab programs as assembly text from the list at the top.

### Lab programs
Pick one of the 39 lab programs to see the question, the program with its hex codes, the data to enter, the expected output
and every key to press. **Fill memory for me** loads the program and data for you; **Check my work** compares your bytes and
results with the answer.

### Information
The kit's specifications and what each key does (see [Device information](#device-information) and
[Keys on the kit](#keys-on-the-kit)). At the end, **⚑ Report a problem** (point at it or tap it) offers **Gmail** or a
**GitHub issue**, each with the report already written: the version, the browser, what the kit showed and the last keys
pressed. **⇄ Visit other versions** (point at it or tap it) lists all the versions; pick one to open it. The one
you are using is marked **you are here**.

## Lab programs

<details>
<summary><b>All 39 programs</b> (click to open)</summary>

| Experiment | ID | Program | Starts at | Answer in |
|---|---|---|---|---|
| Exp 1: data transfer | 1A | Store 8-bit data in a register | 8000H | register C |
| Exp 1: data transfer | 1B | Store the accumulator in a register | 8000H | registers A, D |
| Exp 1: data transfer | 1C | Memory to accumulator to register (direct addressing) | 8000H | registers A, E |
| Exp 1: data transfer | 1D | Memory to accumulator to register (indirect addressing) | 8000H | registers A, B |
| Exp 1: data transfer | 1E | Two memory locations into D and E | 8000H | registers D, E |
| Exp 1: data transfer | 1F | Store the accumulator in memory | 8000H | register A; 8050H |
| Exp 1: data transfer | 1G | Two memory locations into a register pair, lower byte back to memory | 8000H | registers B, C, A; 8052H |
| Exp 2: 8-bit sum | 2A | Add two 8-bit hex numbers, 8-bit sum (memory) | 8000H | 8052H |
| Exp 2: 8-bit sum | 2B | Add two BCD numbers, 8-bit sum (memory) | 8000H | 8052H |
| Exp 2: 8-bit sum | 2C | Add two 8-bit hex numbers, 8-bit sum (registers) | 8000H | register C |
| Exp 2: 8-bit sum | 2D | Add two BCD numbers, 8-bit sum (registers) | 8000H | register C |
| Exp 3: 16-bit sum | 3A | Add two 8-bit hex numbers, 16-bit sum | 8000H | 8052H–8053H |
| Exp 3: 16-bit sum | 3B | Add two BCD numbers, 16-bit sum | 8000H | 8052H–8053H |
| Exp 4: complements | 4A | 1's complement of an 8-bit number | 8000H | 8051H |
| Exp 4: complements | 4B | 2's complement of an 8-bit number (direct addressing) | 8000H | 8051H |
| Exp 4: complements | 4C (8-bit) | 1's and 2's complement in one program (8-bit) | 8000H | 8051H–8052H |
| Exp 4: complements | 4C | 1's and 2's complement of a 16-bit number | 8000H | 8052H–8055H |
| Exp 5: compare two numbers | 5A | Largest of two 8-bit numbers | 8000H | 8052H |
| Exp 5: compare two numbers | 5B | Smallest of two 8-bit numbers | 8000H | 8052H |
| Exp 5: compare two numbers | 5C | Largest of two 16-bit numbers | 8000H | 8054H–8055H |
| Exp 5: compare two numbers | 5D | Smallest of two 16-bit numbers | 8000H | 8054H–8055H |
| Exp 6: array largest/smallest | 6A | Largest number in an array of four | 8000H | 8054H |
| Exp 6: array largest/smallest | 6B | Smallest number in an array of four | 8000H | 8054H |
| Exp 7: block move, parity | 7A | Move a block of data | 8000H | 8060H–8064H |
| Exp 7: block move, parity | 7B | Even or odd parity (EEH or 00H) | 8000H | 8051H |
| Exp 8: conversions | 8A | Hexadecimal to decimal (BCD) | 8000H | 8051H |
| Exp 8: conversions | 8B | Decimal (BCD) to hexadecimal | 8000H | 8051H |
| Exp 9: sum of array | 9A | Sum of an array, 8-bit sum | 8008H | 8007H |
| Exp 9: sum of array | 9B | Sum of an array, 16-bit sum | 8009H | 8007H–8008H |
| Exp 10: sorting | 10A | Sort six numbers in ascending order | 8000H | 8050H–8055H |
| Exp 10: sorting | 10B | Sort six numbers in descending order | 8000H | 8050H–8055H |
| Extra programs | X1 | Subtract two 8-bit numbers (with borrow) | 8000H | 8052H–8053H |
| Extra programs | X2 | Add two 16-bit numbers (DAD) | 8000H | 8054H–8056H |
| Extra programs | X3 | Multiply two 8-bit numbers (repeated addition) | 8000H | 8052H–8053H |
| Extra programs | X4 | Divide two 8-bit numbers (repeated subtraction) | 8000H | 8052H–8053H |
| Extra programs | X5 | Mask the lower and upper nibbles | 8000H | 8051H–8052H |
| Extra programs | X6 | Combine two nibbles into one byte | 8000H | 8052H |
| Extra programs | X7 | Multiply by 2 using bit rotation | 8000H | 8051H–8052H |
| Extra programs | X8 | Count the 1s in a byte | 8000H | 8051H |

</details>

Every program ends with `HLT` (76). **Check my work** also accepts `CF` (RST 1) as the last byte.

## Hex codes of all 246 instructions

<details>
<summary><b>All 246 instructions</b>, sorted by hex code (click to open)</summary>

| Hex | Instruction | Bytes | What it does |
|---|---|---|---|
| **00** | `NOP` | 1 | Does nothing for one instruction. Flags: none. |
| **01** | `LXI B,data16` | 3 | Loads the next two bytes into BC (low byte first). Flags: none. |
| **02** | `STAX B` | 1 | Stores A at the address in BC. Flags: none. |
| **03** | `INX B` | 1 | Adds 1 to BC as a 16-bit number. Flags: none. |
| **04** | `INR B` | 1 | Adds 1 to B (B ← B + 1). Flags: S, Z, AC, P; CY does not change. |
| **05** | `DCR B` | 1 | Subtracts 1 from B (B ← B − 1). Flags: S, Z, AC, P; CY does not change. |
| **06** | `MVI B,data` | 2 | Loads the next byte into B (B ← data). Flags: none. |
| **07** | `RLC` | 1 | Rotates A left: bit 7 goes to bit 0 and to CY. Flags: CY only. |
| **09** | `DAD B` | 1 | Adds BC to HL (HL ← HL + BC). Flags: CY only. |
| **0A** | `LDAX B` | 1 | Loads A from the address in BC. Flags: none. |
| **0B** | `DCX B` | 1 | Subtracts 1 from BC as a 16-bit number. Flags: none. |
| **0C** | `INR C` | 1 | Adds 1 to C (C ← C + 1). Flags: S, Z, AC, P; CY does not change. |
| **0D** | `DCR C` | 1 | Subtracts 1 from C (C ← C − 1). Flags: S, Z, AC, P; CY does not change. |
| **0E** | `MVI C,data` | 2 | Loads the next byte into C (C ← data). Flags: none. |
| **0F** | `RRC` | 1 | Rotates A right: bit 0 goes to bit 7 and to CY. Flags: CY only. |
| **11** | `LXI D,data16` | 3 | Loads the next two bytes into DE (low byte first). Flags: none. |
| **12** | `STAX D` | 1 | Stores A at the address in DE. Flags: none. |
| **13** | `INX D` | 1 | Adds 1 to DE as a 16-bit number. Flags: none. |
| **14** | `INR D` | 1 | Adds 1 to D (D ← D + 1). Flags: S, Z, AC, P; CY does not change. |
| **15** | `DCR D` | 1 | Subtracts 1 from D (D ← D − 1). Flags: S, Z, AC, P; CY does not change. |
| **16** | `MVI D,data` | 2 | Loads the next byte into D (D ← data). Flags: none. |
| **17** | `RAL` | 1 | Rotates A left through the carry: bit 7 goes to CY, CY goes to bit 0. Flags: CY only. |
| **19** | `DAD D` | 1 | Adds DE to HL (HL ← HL + DE). Flags: CY only. |
| **1A** | `LDAX D` | 1 | Loads A from the address in DE. Flags: none. |
| **1B** | `DCX D` | 1 | Subtracts 1 from DE as a 16-bit number. Flags: none. |
| **1C** | `INR E` | 1 | Adds 1 to E (E ← E + 1). Flags: S, Z, AC, P; CY does not change. |
| **1D** | `DCR E` | 1 | Subtracts 1 from E (E ← E − 1). Flags: S, Z, AC, P; CY does not change. |
| **1E** | `MVI E,data` | 2 | Loads the next byte into E (E ← data). Flags: none. |
| **1F** | `RAR` | 1 | Rotates A right through the carry: bit 0 goes to CY, CY goes to bit 7. Flags: CY only. |
| **20** | `RIM` | 1 | Reads the interrupt mask and the serial input line into A. Flags: none. In this simulator it has no effect. |
| **21** | `LXI H,data16` | 3 | Loads the next two bytes into HL (low byte first). Flags: none. |
| **22** | `SHLD addr` | 3 | Stores L at addr and H at addr + 1. Flags: none. |
| **23** | `INX H` | 1 | Adds 1 to HL as a 16-bit number. Flags: none. |
| **24** | `INR H` | 1 | Adds 1 to H (H ← H + 1). Flags: S, Z, AC, P; CY does not change. |
| **25** | `DCR H` | 1 | Subtracts 1 from H (H ← H − 1). Flags: S, Z, AC, P; CY does not change. |
| **26** | `MVI H,data` | 2 | Loads the next byte into H (H ← data). Flags: none. |
| **27** | `DAA` | 1 | Adjusts A to a decimal (BCD) result after an addition. Flags: all. |
| **29** | `DAD H` | 1 | Adds HL to HL (HL ← HL + HL). Flags: CY only. |
| **2A** | `LHLD addr` | 3 | Loads L from addr and H from addr + 1. Flags: none. |
| **2B** | `DCX H` | 1 | Subtracts 1 from HL as a 16-bit number. Flags: none. |
| **2C** | `INR L` | 1 | Adds 1 to L (L ← L + 1). Flags: S, Z, AC, P; CY does not change. |
| **2D** | `DCR L` | 1 | Subtracts 1 from L (L ← L − 1). Flags: S, Z, AC, P; CY does not change. |
| **2E** | `MVI L,data` | 2 | Loads the next byte into L (L ← data). Flags: none. |
| **2F** | `CMA` | 1 | Complements A: every bit flips (A ← NOT A, 1's complement). Flags: none. |
| **30** | `SIM` | 1 | Sets the interrupt mask and the serial output line from A. Flags: none. In this simulator it has no effect. |
| **31** | `LXI SP,data16` | 3 | Loads the next two bytes into SP (low byte first). Flags: none. |
| **32** | `STA addr` | 3 | Stores A at the memory address addr ([addr] ← A). Flags: none. |
| **33** | `INX SP` | 1 | Adds 1 to SP as a 16-bit number. Flags: none. |
| **34** | `INR M` | 1 | Adds 1 to M (M ← M + 1). M is the memory byte at the address in HL. Flags: S, Z, AC, P; CY does not change. |
| **35** | `DCR M` | 1 | Subtracts 1 from M (M ← M − 1). M is the memory byte at the address in HL. Flags: S, Z, AC, P; CY does not change. |
| **36** | `MVI M,data` | 2 | Loads the next byte into M (M ← data). M is the memory byte at the address in HL. Flags: none. |
| **37** | `STC` | 1 | Sets the carry (CY ← 1). Flags: CY only. |
| **39** | `DAD SP` | 1 | Adds SP to HL (HL ← HL + SP). Flags: CY only. |
| **3A** | `LDA addr` | 3 | Loads A from the memory address addr (A ← [addr]). Flags: none. |
| **3B** | `DCX SP` | 1 | Subtracts 1 from SP as a 16-bit number. Flags: none. |
| **3C** | `INR A` | 1 | Adds 1 to A (A ← A + 1). Flags: S, Z, AC, P; CY does not change. |
| **3D** | `DCR A` | 1 | Subtracts 1 from A (A ← A − 1). Flags: S, Z, AC, P; CY does not change. |
| **3E** | `MVI A,data` | 2 | Loads the next byte into A (A ← data). Flags: none. |
| **3F** | `CMC` | 1 | Complements the carry (CY ← NOT CY). Flags: CY only. |
| **40** | `MOV B,B` | 1 | Copies B into B (B ← B). Flags: none. |
| **41** | `MOV B,C` | 1 | Copies C into B (B ← C). Flags: none. |
| **42** | `MOV B,D` | 1 | Copies D into B (B ← D). Flags: none. |
| **43** | `MOV B,E` | 1 | Copies E into B (B ← E). Flags: none. |
| **44** | `MOV B,H` | 1 | Copies H into B (B ← H). Flags: none. |
| **45** | `MOV B,L` | 1 | Copies L into B (B ← L). Flags: none. |
| **46** | `MOV B,M` | 1 | Copies M into B (B ← M). M is the memory byte at the address in HL. Flags: none. |
| **47** | `MOV B,A` | 1 | Copies A into B (B ← A). Flags: none. |
| **48** | `MOV C,B` | 1 | Copies B into C (C ← B). Flags: none. |
| **49** | `MOV C,C` | 1 | Copies C into C (C ← C). Flags: none. |
| **4A** | `MOV C,D` | 1 | Copies D into C (C ← D). Flags: none. |
| **4B** | `MOV C,E` | 1 | Copies E into C (C ← E). Flags: none. |
| **4C** | `MOV C,H` | 1 | Copies H into C (C ← H). Flags: none. |
| **4D** | `MOV C,L` | 1 | Copies L into C (C ← L). Flags: none. |
| **4E** | `MOV C,M` | 1 | Copies M into C (C ← M). M is the memory byte at the address in HL. Flags: none. |
| **4F** | `MOV C,A` | 1 | Copies A into C (C ← A). Flags: none. |
| **50** | `MOV D,B` | 1 | Copies B into D (D ← B). Flags: none. |
| **51** | `MOV D,C` | 1 | Copies C into D (D ← C). Flags: none. |
| **52** | `MOV D,D` | 1 | Copies D into D (D ← D). Flags: none. |
| **53** | `MOV D,E` | 1 | Copies E into D (D ← E). Flags: none. |
| **54** | `MOV D,H` | 1 | Copies H into D (D ← H). Flags: none. |
| **55** | `MOV D,L` | 1 | Copies L into D (D ← L). Flags: none. |
| **56** | `MOV D,M` | 1 | Copies M into D (D ← M). M is the memory byte at the address in HL. Flags: none. |
| **57** | `MOV D,A` | 1 | Copies A into D (D ← A). Flags: none. |
| **58** | `MOV E,B` | 1 | Copies B into E (E ← B). Flags: none. |
| **59** | `MOV E,C` | 1 | Copies C into E (E ← C). Flags: none. |
| **5A** | `MOV E,D` | 1 | Copies D into E (E ← D). Flags: none. |
| **5B** | `MOV E,E` | 1 | Copies E into E (E ← E). Flags: none. |
| **5C** | `MOV E,H` | 1 | Copies H into E (E ← H). Flags: none. |
| **5D** | `MOV E,L` | 1 | Copies L into E (E ← L). Flags: none. |
| **5E** | `MOV E,M` | 1 | Copies M into E (E ← M). M is the memory byte at the address in HL. Flags: none. |
| **5F** | `MOV E,A` | 1 | Copies A into E (E ← A). Flags: none. |
| **60** | `MOV H,B` | 1 | Copies B into H (H ← B). Flags: none. |
| **61** | `MOV H,C` | 1 | Copies C into H (H ← C). Flags: none. |
| **62** | `MOV H,D` | 1 | Copies D into H (H ← D). Flags: none. |
| **63** | `MOV H,E` | 1 | Copies E into H (H ← E). Flags: none. |
| **64** | `MOV H,H` | 1 | Copies H into H (H ← H). Flags: none. |
| **65** | `MOV H,L` | 1 | Copies L into H (H ← L). Flags: none. |
| **66** | `MOV H,M` | 1 | Copies M into H (H ← M). M is the memory byte at the address in HL. Flags: none. |
| **67** | `MOV H,A` | 1 | Copies A into H (H ← A). Flags: none. |
| **68** | `MOV L,B` | 1 | Copies B into L (L ← B). Flags: none. |
| **69** | `MOV L,C` | 1 | Copies C into L (L ← C). Flags: none. |
| **6A** | `MOV L,D` | 1 | Copies D into L (L ← D). Flags: none. |
| **6B** | `MOV L,E` | 1 | Copies E into L (L ← E). Flags: none. |
| **6C** | `MOV L,H` | 1 | Copies H into L (L ← H). Flags: none. |
| **6D** | `MOV L,L` | 1 | Copies L into L (L ← L). Flags: none. |
| **6E** | `MOV L,M` | 1 | Copies M into L (L ← M). M is the memory byte at the address in HL. Flags: none. |
| **6F** | `MOV L,A` | 1 | Copies A into L (L ← A). Flags: none. |
| **70** | `MOV M,B` | 1 | Copies B into M (M ← B). M is the memory byte at the address in HL. Flags: none. |
| **71** | `MOV M,C` | 1 | Copies C into M (M ← C). M is the memory byte at the address in HL. Flags: none. |
| **72** | `MOV M,D` | 1 | Copies D into M (M ← D). M is the memory byte at the address in HL. Flags: none. |
| **73** | `MOV M,E` | 1 | Copies E into M (M ← E). M is the memory byte at the address in HL. Flags: none. |
| **74** | `MOV M,H` | 1 | Copies H into M (M ← H). M is the memory byte at the address in HL. Flags: none. |
| **75** | `MOV M,L` | 1 | Copies L into M (M ← L). M is the memory byte at the address in HL. Flags: none. |
| **76** | `HLT` | 1 | Halts the processor: the program ends and the kit shows CoMMAnd: again. Flags: none. |
| **77** | `MOV M,A` | 1 | Copies A into M (M ← A). M is the memory byte at the address in HL. Flags: none. |
| **78** | `MOV A,B` | 1 | Copies B into A (A ← B). Flags: none. |
| **79** | `MOV A,C` | 1 | Copies C into A (A ← C). Flags: none. |
| **7A** | `MOV A,D` | 1 | Copies D into A (A ← D). Flags: none. |
| **7B** | `MOV A,E` | 1 | Copies E into A (A ← E). Flags: none. |
| **7C** | `MOV A,H` | 1 | Copies H into A (A ← H). Flags: none. |
| **7D** | `MOV A,L` | 1 | Copies L into A (A ← L). Flags: none. |
| **7E** | `MOV A,M` | 1 | Copies M into A (A ← M). M is the memory byte at the address in HL. Flags: none. |
| **7F** | `MOV A,A` | 1 | Copies A into A (A ← A). Flags: none. |
| **80** | `ADD B` | 1 | Adds B to A (A ← A + B). Flags: all. |
| **81** | `ADD C` | 1 | Adds C to A (A ← A + C). Flags: all. |
| **82** | `ADD D` | 1 | Adds D to A (A ← A + D). Flags: all. |
| **83** | `ADD E` | 1 | Adds E to A (A ← A + E). Flags: all. |
| **84** | `ADD H` | 1 | Adds H to A (A ← A + H). Flags: all. |
| **85** | `ADD L` | 1 | Adds L to A (A ← A + L). Flags: all. |
| **86** | `ADD M` | 1 | Adds M to A (A ← A + M). M is the memory byte at the address in HL. Flags: all. |
| **87** | `ADD A` | 1 | Adds A to A (A ← A + A). Flags: all. |
| **88** | `ADC B` | 1 | Adds B and the carry to A (A ← A + B + CY). Flags: all. |
| **89** | `ADC C` | 1 | Adds C and the carry to A (A ← A + C + CY). Flags: all. |
| **8A** | `ADC D` | 1 | Adds D and the carry to A (A ← A + D + CY). Flags: all. |
| **8B** | `ADC E` | 1 | Adds E and the carry to A (A ← A + E + CY). Flags: all. |
| **8C** | `ADC H` | 1 | Adds H and the carry to A (A ← A + H + CY). Flags: all. |
| **8D** | `ADC L` | 1 | Adds L and the carry to A (A ← A + L + CY). Flags: all. |
| **8E** | `ADC M` | 1 | Adds M and the carry to A (A ← A + M + CY). M is the memory byte at the address in HL. Flags: all. |
| **8F** | `ADC A` | 1 | Adds A and the carry to A (A ← A + A + CY). Flags: all. |
| **90** | `SUB B` | 1 | Subtracts B from A (A ← A − B). Flags: all. |
| **91** | `SUB C` | 1 | Subtracts C from A (A ← A − C). Flags: all. |
| **92** | `SUB D` | 1 | Subtracts D from A (A ← A − D). Flags: all. |
| **93** | `SUB E` | 1 | Subtracts E from A (A ← A − E). Flags: all. |
| **94** | `SUB H` | 1 | Subtracts H from A (A ← A − H). Flags: all. |
| **95** | `SUB L` | 1 | Subtracts L from A (A ← A − L). Flags: all. |
| **96** | `SUB M` | 1 | Subtracts M from A (A ← A − M). M is the memory byte at the address in HL. Flags: all. |
| **97** | `SUB A` | 1 | Subtracts A from A (A ← A − A). Flags: all. |
| **98** | `SBB B` | 1 | Subtracts B and the borrow from A (A ← A − B − CY). Flags: all. |
| **99** | `SBB C` | 1 | Subtracts C and the borrow from A (A ← A − C − CY). Flags: all. |
| **9A** | `SBB D` | 1 | Subtracts D and the borrow from A (A ← A − D − CY). Flags: all. |
| **9B** | `SBB E` | 1 | Subtracts E and the borrow from A (A ← A − E − CY). Flags: all. |
| **9C** | `SBB H` | 1 | Subtracts H and the borrow from A (A ← A − H − CY). Flags: all. |
| **9D** | `SBB L` | 1 | Subtracts L and the borrow from A (A ← A − L − CY). Flags: all. |
| **9E** | `SBB M` | 1 | Subtracts M and the borrow from A (A ← A − M − CY). M is the memory byte at the address in HL. Flags: all. |
| **9F** | `SBB A` | 1 | Subtracts A and the borrow from A (A ← A − A − CY). Flags: all. |
| **A0** | `ANA B` | 1 | ANDs B with A (A ← A AND B). Flags: all; CY = 0, AC = 1. |
| **A1** | `ANA C` | 1 | ANDs C with A (A ← A AND C). Flags: all; CY = 0, AC = 1. |
| **A2** | `ANA D` | 1 | ANDs D with A (A ← A AND D). Flags: all; CY = 0, AC = 1. |
| **A3** | `ANA E` | 1 | ANDs E with A (A ← A AND E). Flags: all; CY = 0, AC = 1. |
| **A4** | `ANA H` | 1 | ANDs H with A (A ← A AND H). Flags: all; CY = 0, AC = 1. |
| **A5** | `ANA L` | 1 | ANDs L with A (A ← A AND L). Flags: all; CY = 0, AC = 1. |
| **A6** | `ANA M` | 1 | ANDs M with A (A ← A AND M). M is the memory byte at the address in HL. Flags: all; CY = 0, AC = 1. |
| **A7** | `ANA A` | 1 | ANDs A with A (A ← A AND A). Flags: all; CY = 0, AC = 1. |
| **A8** | `XRA B` | 1 | XORs B with A (A ← A XOR B). Flags: all; CY = 0, AC = 0. |
| **A9** | `XRA C` | 1 | XORs C with A (A ← A XOR C). Flags: all; CY = 0, AC = 0. |
| **AA** | `XRA D` | 1 | XORs D with A (A ← A XOR D). Flags: all; CY = 0, AC = 0. |
| **AB** | `XRA E` | 1 | XORs E with A (A ← A XOR E). Flags: all; CY = 0, AC = 0. |
| **AC** | `XRA H` | 1 | XORs H with A (A ← A XOR H). Flags: all; CY = 0, AC = 0. |
| **AD** | `XRA L` | 1 | XORs L with A (A ← A XOR L). Flags: all; CY = 0, AC = 0. |
| **AE** | `XRA M` | 1 | XORs M with A (A ← A XOR M). M is the memory byte at the address in HL. Flags: all; CY = 0, AC = 0. |
| **AF** | `XRA A` | 1 | XORs A with A (A ← A XOR A). Flags: all; CY = 0, AC = 0. |
| **B0** | `ORA B` | 1 | ORs B with A (A ← A OR B). Flags: all; CY = 0, AC = 0. |
| **B1** | `ORA C` | 1 | ORs C with A (A ← A OR C). Flags: all; CY = 0, AC = 0. |
| **B2** | `ORA D` | 1 | ORs D with A (A ← A OR D). Flags: all; CY = 0, AC = 0. |
| **B3** | `ORA E` | 1 | ORs E with A (A ← A OR E). Flags: all; CY = 0, AC = 0. |
| **B4** | `ORA H` | 1 | ORs H with A (A ← A OR H). Flags: all; CY = 0, AC = 0. |
| **B5** | `ORA L` | 1 | ORs L with A (A ← A OR L). Flags: all; CY = 0, AC = 0. |
| **B6** | `ORA M` | 1 | ORs M with A (A ← A OR M). M is the memory byte at the address in HL. Flags: all; CY = 0, AC = 0. |
| **B7** | `ORA A` | 1 | ORs A with A (A ← A OR A). Flags: all; CY = 0, AC = 0. |
| **B8** | `CMP B` | 1 | Compares A with B: Z = 1 if they are equal, CY = 1 if A is smaller. A does not change. Flags: all. |
| **B9** | `CMP C` | 1 | Compares A with C: Z = 1 if they are equal, CY = 1 if A is smaller. A does not change. Flags: all. |
| **BA** | `CMP D` | 1 | Compares A with D: Z = 1 if they are equal, CY = 1 if A is smaller. A does not change. Flags: all. |
| **BB** | `CMP E` | 1 | Compares A with E: Z = 1 if they are equal, CY = 1 if A is smaller. A does not change. Flags: all. |
| **BC** | `CMP H` | 1 | Compares A with H: Z = 1 if they are equal, CY = 1 if A is smaller. A does not change. Flags: all. |
| **BD** | `CMP L` | 1 | Compares A with L: Z = 1 if they are equal, CY = 1 if A is smaller. A does not change. Flags: all. |
| **BE** | `CMP M` | 1 | Compares A with M: Z = 1 if they are equal, CY = 1 if A is smaller. A does not change. M is the memory byte at the address in HL. Flags: all. |
| **BF** | `CMP A` | 1 | Compares A with A: Z = 1 if they are equal, CY = 1 if A is smaller. A does not change. Flags: all. |
| **C0** | `RNZ` | 1 | Returns from a subroutine if the result was not zero (Z = 0). Flags: none. |
| **C1** | `POP B` | 1 | Takes the top two stack bytes back into BC (SP ← SP + 2). Flags: none. |
| **C2** | `JNZ addr` | 3 | Jumps to addr if the result was not zero (Z = 0). Flags: none. |
| **C3** | `JMP addr` | 3 | Jumps to addr. Flags: none. |
| **C4** | `CNZ addr` | 3 | Calls the subroutine at addr if the result was not zero (Z = 0). Flags: none. |
| **C5** | `PUSH B` | 1 | Saves BC on the stack (SP ← SP − 2). Flags: none. |
| **C6** | `ADI data` | 2 | Adds the next byte (data) to A (A ← A + the next byte (data)). Flags: all. |
| **C7** | `RST 0` | 1 | Restart 0: calls address 0000H. On the kit an RST hands control back to the monitor. Flags: none. |
| **C8** | `RZ` | 1 | Returns from a subroutine if the result was zero (Z = 1). Flags: none. |
| **C9** | `RET` | 1 | Returns from a subroutine: takes the return address from the stack. Flags: none. |
| **CA** | `JZ addr` | 3 | Jumps to addr if the result was zero (Z = 1). Flags: none. |
| **CC** | `CZ addr` | 3 | Calls the subroutine at addr if the result was zero (Z = 1). Flags: none. |
| **CD** | `CALL addr` | 3 | Calls the subroutine at addr: saves the return address on the stack and jumps. Flags: none. |
| **CE** | `ACI data` | 2 | Adds the next byte (data) and the carry to A (A ← A + the next byte (data) + CY). Flags: all. |
| **CF** | `RST 1` | 1 | Restart 1: calls address 0008H. On the kit an RST hands control back to the monitor; CF (RST 1) is the usual way to end a program. Flags: none. |
| **D0** | `RNC` | 1 | Returns from a subroutine if there is no carry (CY = 0). Flags: none. |
| **D1** | `POP D` | 1 | Takes the top two stack bytes back into DE (SP ← SP + 2). Flags: none. |
| **D2** | `JNC addr` | 3 | Jumps to addr if there is no carry (CY = 0). Flags: none. |
| **D3** | `OUT port` | 2 | Sends A to the output port. Flags: none. In this simulator no device is connected. |
| **D4** | `CNC addr` | 3 | Calls the subroutine at addr if there is no carry (CY = 0). Flags: none. |
| **D5** | `PUSH D` | 1 | Saves DE on the stack (SP ← SP − 2). Flags: none. |
| **D6** | `SUI data` | 2 | Subtracts the next byte (data) from A (A ← A − the next byte (data)). Flags: all. |
| **D7** | `RST 2` | 1 | Restart 2: calls address 0010H. On the kit an RST hands control back to the monitor. Flags: none. |
| **D8** | `RC` | 1 | Returns from a subroutine if there is a carry (CY = 1). Flags: none. |
| **DA** | `JC addr` | 3 | Jumps to addr if there is a carry (CY = 1). Flags: none. |
| **DB** | `IN port` | 2 | Reads a byte from the input port into A. Flags: none. In this simulator no device is connected. |
| **DC** | `CC addr` | 3 | Calls the subroutine at addr if there is a carry (CY = 1). Flags: none. |
| **DE** | `SBI data` | 2 | Subtracts the next byte (data) and the borrow from A (A ← A − the next byte (data) − CY). Flags: all. |
| **DF** | `RST 3` | 1 | Restart 3: calls address 0018H. On the kit an RST hands control back to the monitor. Flags: none. |
| **E0** | `RPO` | 1 | Returns from a subroutine if parity is odd (P = 0). Flags: none. |
| **E1** | `POP H` | 1 | Takes the top two stack bytes back into HL (SP ← SP + 2). Flags: none. |
| **E2** | `JPO addr` | 3 | Jumps to addr if parity is odd (P = 0). Flags: none. |
| **E3** | `XTHL` | 1 | Swaps HL with the two bytes at the top of the stack. Flags: none. |
| **E4** | `CPO addr` | 3 | Calls the subroutine at addr if parity is odd (P = 0). Flags: none. |
| **E5** | `PUSH H` | 1 | Saves HL on the stack (SP ← SP − 2). Flags: none. |
| **E6** | `ANI data` | 2 | ANDs the next byte (data) with A (A ← A AND the next byte (data)). Flags: all; CY = 0, AC = 1. |
| **E7** | `RST 4` | 1 | Restart 4: calls address 0020H. On the kit an RST hands control back to the monitor. Flags: none. |
| **E8** | `RPE` | 1 | Returns from a subroutine if parity is even (P = 1). Flags: none. |
| **E9** | `PCHL` | 1 | Jumps to the address in HL (PC ← HL). Flags: none. |
| **EA** | `JPE addr` | 3 | Jumps to addr if parity is even (P = 1). Flags: none. |
| **EB** | `XCHG` | 1 | Swaps HL with DE. Flags: none. |
| **EC** | `CPE addr` | 3 | Calls the subroutine at addr if parity is even (P = 1). Flags: none. |
| **EE** | `XRI data` | 2 | XORs the next byte (data) with A (A ← A XOR the next byte (data)). Flags: all; CY = 0, AC = 0. |
| **EF** | `RST 5` | 1 | Restart 5: calls address 0028H. On the kit an RST hands control back to the monitor. Flags: none. |
| **F0** | `RP` | 1 | Returns from a subroutine if the result is plus (S = 0). Flags: none. |
| **F1** | `POP PSW` | 1 | Takes the top two stack bytes back into A and the flags (SP ← SP + 2). Flags: all, from the stack. |
| **F2** | `JP addr` | 3 | Jumps to addr if the result is plus (S = 0). Flags: none. |
| **F3** | `DI` | 1 | Disables interrupts. Flags: none. In this simulator it has no effect. |
| **F4** | `CP addr` | 3 | Calls the subroutine at addr if the result is plus (S = 0). Flags: none. |
| **F5** | `PUSH PSW` | 1 | Saves A and the flags on the stack (SP ← SP − 2). Flags: none. |
| **F6** | `ORI data` | 2 | ORs the next byte (data) with A (A ← A OR the next byte (data)). Flags: all; CY = 0, AC = 0. |
| **F7** | `RST 6` | 1 | Restart 6: calls address 0030H. On the kit an RST hands control back to the monitor. Flags: none. |
| **F8** | `RM` | 1 | Returns from a subroutine if the result is minus (S = 1). Flags: none. |
| **F9** | `SPHL` | 1 | Copies HL into the stack pointer (SP ← HL). Flags: none. |
| **FA** | `JM addr` | 3 | Jumps to addr if the result is minus (S = 1). Flags: none. |
| **FB** | `EI` | 1 | Enables interrupts. Flags: none. In this simulator it has no effect. |
| **FC** | `CM addr` | 3 | Calls the subroutine at addr if the result is minus (S = 1). Flags: none. |
| **FE** | `CPI data` | 2 | Compares A with the next byte (data): Z = 1 if they are equal, CY = 1 if A is smaller. A does not change. Flags: all. |
| **FF** | `RST 7` | 1 | Restart 7: calls address 0038H. On the kit an RST hands control back to the monitor. Flags: none. |

</details>

`data` is one byte, `data16` and `addr` are two bytes (low byte first), `port` is one byte. The 10 codes not listed
(08, 10, 18, 28, 38, CB, D9, DD, ED and FD) are not 8085 instructions.

## How the simulator behaves

| Topic | Behaviour |
|---|---|
| **Memory** | All 64 KB (0000H–FFFFH) can be changed and starts empty (00H). On the lab kit 0000H–7FFFH is the monitor ROM, so put programs you will run there at 8000H–FFFFH, as the lab programs do. |
| **Reset** | <kbd>RST</kbd> sends the 8085 to 0000H and shows `CoMMAnd:`; your RAM and saved registers stay. |
| **End of a program** | `HLT` (76) or `RST n` (for example `CF` = RST 1) ends the run and the display shows `CoMMAnd:` again. Either way the registers are saved for the register check. |
| **Endless loops** | A program that never stops keeps running; <kbd>RST</kbd> stops it. |
| **Single step** | <kbd>EXE</kbd> → <kbd>ENTER</kbd> → a digit (`SinGLE?`) → <kbd>ENTER</kbd> → address → <kbd>ENTER</kbd>, then each <kbd>ENTER</kbd> runs one instruction. |
| **Unknown opcodes** | 08, 10, 18, 28, 38, CB, D9, DD, ED and FD stop the run with `Err` and the opcode. |
| **Interrupts and serial lines** | `EI`, `DI`, `RIM` and `SIM` are accepted but do nothing; `IN` and `OUT` skip their port number. |
| **Refresh** | The page opens again on the same tab with the same RAM and registers (see below). |

### Your work is kept

The page saves, in your browser on this device only:

- the tab you are on, the lab program you picked and where the memory table is,
- the program you typed in the **Assembler** and its start address (Version 3),
- the memory (0000H–FFFFH) and the registers and flags,
- whether the last program has run, so **Check my work** still works after a refresh,
- your day or night choice.

It stays until you clear the browser's site data (cache) for the page. To empty the kit itself, press **Clear all**.
Nothing leaves your device. If a browser or an embedded viewer does not allow storage, the page simply starts fresh each time.

## Keys on the kit

| Key | What it does | Version 1 | Version 2 and 3 |
|---|---|---|---|
| 0–9, A–F | Hex digits for addresses and data | ✅ Works | ✅ Works |
| RST | Resets the kit; the display shows Command: | ✅ Works | ✅ Works |
| ESC | Goes back to Command: | ✅ Works | ✅ Works |
| SUB | Examine or change memory (MEMory?) or registers (rEG ?) | ✅ Works | ✅ Works |
| EXE | Runs a program at full speed or one step at a time | ✅ Works | ✅ Works |
| ENTER | Confirms; stores a byte and moves to the next address | ✅ Works | ✅ Works |
| PREV | Goes back one address or register | ✅ Works | ✅ Works |
| MOV | Copies a block of memory: start, end, destination | ⏳ `Err` | ✅ Works |
| COMP | Compares two blocks of memory: start, end, second block | ⏳ `Err` | ✅ Works |
| SI/P | Serial input: loads a program from a PC. In Version 2 and 3 it opens a .hex file (Intel HEX) | ⏳ `Err` | ✅ Works |
| SO/P | Serial output: sends data to a PC. In Version 2 and 3 it saves a block of memory as a .hex file (Intel HEX) | ⏳ `Err` | ✅ Works |
| USER | Two user-defined function keys. In Version 2 and 3 each runs your own program from an address it remembers | ⏳ `Err` | ✅ Works |

In Version 1 the last five keys show `Err` & all the remaining keys were updated in Version 2.

## Device information

<details>
<summary><b>Specifications of the lab kit</b> (click to open)</summary>

| Item | Detail |
|---|---|
| Name | 8085 Based Microprocessor Trainer Kit |
| Model | LGS85L |
| Board | 8085L, PCB number LGSB13-108_V1.1 |
| Processor | 8085: 8-bit data, 16-bit address, so 64 KB of memory space (0000H–FFFFH) |
| Monitor program | In the Monitor EPROM, a Winbond W27C512-70 |
| User RAM | 8000H–FFFFH, 32 KB |
| Display | 8-digit red seven-segment LED: address on the left 4 digits, data on the right 2 |
| Keypad | 28 keys: 16 hex keys (0–F) and 12 function keys |
| PC link | RS232 port (9-pin D) and USB port (type B), TX and RX LEDs, switch SW1 marked RS232 / USB |
| Expansion | Ribbon-cable connectors FRC1 (50-pin) and FRC2 |

</details>

## Day and night, glows and effects

- **The switch** at the end of the header slides the sun across and turns it into a crescent moon as the stars come out.
  Until you choose, the page follows your device's light or dark setting.
- **Both themes** use the same soft glow colour: violet by day, lavender by night. The kit itself keeps the wood, board
  and red LED colours of the real device in both.
- **Version 3** uses soft greys by day, a darker heading row on every table and its own shade for every second row.
- **Tabs:** the whole outer border of the tab panel glows softly and pulses each time you switch tabs; the border of the
  active tab glows too and the underline slides across to it.
- **Buttons and fields** glow on hover and when you reach them with <kbd>Tab</kbd>.
- **How to use:** the step you point at (or tap) lights up in its card's colour and its keys light up in order.
- **Memory table:** light runs to the byte you point at, from its row address and from its column digit and fades back
  when you move away.
- **Kit:** keys ripple where you press them, the display glows briefly when it changes and changed values glow in the
  Inside the 8085 tab.
- All effects are short and light on the processor and they switch off when your device asks for reduced motion.

## Phones, tablets and desktops

- The layout adapts from a 360 px phone to a wide desktop. On phones and tablets the kit sits above the tabs.
- On a large screen the kit stays in view on the left while the tabs scroll on the right, so you can read long steps and
  keep pressing keys.
- Large touch targets, a short vibration on key taps (where the phone allows it) and no accidental zoom on double tap.
- Every key works from the keyboard and the kit keys can be reached with <kbd>Tab</kbd>.
- Screen readers hear the display text, the key names, the tabs and the theme switch.
- The footer stays at the bottom of the screen on short pages.

## Browser support

| Browser | Result |
|---|---|
| Google Chrome | ✅ tested by hand; self-test passed (16 of 16 checks) in version 159 |
| Microsoft Edge | ✅ tested by hand; self-test passed in version 159 |
| Brave | ✅ tested by hand; self-test passed in version 1.101 |
| Mozilla Firefox | ✅ tested by hand; self-test passed in version 162 |
| Safari | ✅ tested by hand |
| Opera, Vivaldi and other Chrome-based browsers | Not tested, but they use the same engine as Chrome, Edge and Brave, so they should work. |

Each self-test opened Version 1 in the browser and checked, on its own: all 39 lab programs (fill memory, run,
**Check my work**), the monitor's screens and keys, the arrow keys, the Hex codes search, all five tabs, the day and night
themes, the report links, the browser features the page needs (container queries, Web Animations, pointer events and
local storage) and that no script error occurred. The self-tests ran on Windows. Any browser from 2023 or later should work.

## Live site

The simulator is published with GitHub Pages. The main link, **[https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/](https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/)**, opens the latest version and
each version has its own folder: 
Version 1 at [https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/version1/](https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/version1/), Version 2 at [https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/version2/](https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/version2/) and Version 3 at [https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/version3/](https://mdrajaulkarim.github.io/8085-Trainer-Kit-Simulator/version3/). A change to a version's `index.html` on the `main` branch updates its page within a minute or two.

To publish your own copy: fork this repository, open **Settings → Pages**, choose **Deploy from a branch**, pick `main` and
the `/ (root)` folder, then **Save**.

## Files

| File | What it is |
|---|---|
| `index.html` | The latest simulator, which the main link opens: Version 3, with a short About text, the program list and a FAQ in its Information tab. |
| `version1/index.html` | Version 1: one self-contained file (HTML, CSS and JavaScript). |
| `version2/index.html` | Version 2: one self-contained file (HTML, CSS and JavaScript). |
| `version3/index.html` | Version 3: the same page at its own link. |
| `README.md` | This guide for the whole site. |
| `sitemap.xml`, `llms.txt`, `og-image.png` | For search engines, AI tools and the picture shown when the link is shared. |

## How it was tested

- **Lab programs:** all 39 programs were checked against a separate 8085 simulator written in Python, then typed into this
  simulator key by key (3,069 key presses in all) and checked with **Check my work** and with the kit's own register view.
- **CPU:** 3,000 random instruction sequences gave identical registers, flags and memory in both simulators and 34
  single-instruction tests cover flags, `DAA`, the stack, calls, jumps, rotates, `XCHG`, `XTHL`, `SPHL` and `PCHL`.
- **Hex codes:** all 246 instructions agree with a separate 8085 assembler (hex code and length) and the CPU
  confirms the length of every instruction that does not jump.
- **Version 2 keys:** `MOV` (including overlapping blocks, both ways), `COMP` (equal blocks and stepping through each
  difference), `SO/P` and `SI/P` (Intel HEX files written and read back, damaged files refused) and both `USER` keys.
- **Version 3 Assembler:** all 246 instructions give the right hex codes, typed as assembly language or as hex codes; all 39 lab
  programs give the hex codes of the Lab programs tab and the right **Output**; 400 random programs with labels were also correct.
- **Keypad monitor:** edge cases such as `PREV` wrapping, writes below 8000H, register editing, single step, endless loops,
  `ESC` from every state and register saving after `HLT` and `RST n`, plus 50,000 random key presses without an error.
- **Page:** every key, keyboard shortcut, tab and button; the Hex codes search, suggestions, sorting and ⤵; the memory table and its ◀ ▶ buttons; refresh keeping your work;
  both themes; phone, tablet and desktop sizes; no console errors.
- **Browsers:** the same self-test passed in Google Chrome, Microsoft Edge, Brave and Firefox
  (see [Browser support](#browser-support)).

## Roadmap

- **Version 1 ✅ done:** the kit and its monitor, 39 lab programs with **Check my work**, the Hex codes tab, Inside the 8085, day and night themes and keyboard shortcuts.
- **Version 2 ✅ done:** `MOV`, `COMP`, `SI/P`, `SO/P` and the two `USER` keys now work.
- **Version 3 ✅ done:** the **Assembler** tab with hex codes as you type, **⤵ Load into the kit** and the **Output** table.
- **Next:** ideas are welcome. Use **⚑ Report a problem** at the end of the Information tab.

---
<br>
<p align="center">© 2026 All copyright belongs to IndiProtoHub LLP<br>Version 1.0 · Version 2.0 · Version 3.0</p>
