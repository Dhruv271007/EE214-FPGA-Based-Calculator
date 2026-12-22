<div align="center">

# 🧮 Four-Digit FPGA Calculator

### A VHDL-based decimal calculator on the Xen10 FPGA, integrating a 4×4 matrix keypad, custom seven-segment decoding, signed arithmetic and multiplexed scrolling output

![VHDL](https://img.shields.io/badge/HDL-VHDL-543DE0?style=for-the-badge)
![FPGA](https://img.shields.io/badge/Platform-Xen10%20FPGA-0071C5?style=for-the-badge)
![Clock](https://img.shields.io/badge/Clock-50%20MHz-555?style=for-the-badge)
![Course](https://img.shields.io/badge/IIT%20Bombay-EE%20214-1F6FEB?style=for-the-badge)

**4×4 keypad** &nbsp;•&nbsp; **Two-flip-flop input synchronisation** &nbsp;•&nbsp; **17.5 ms debounce** &nbsp;•&nbsp; **FSM-controlled calculator** &nbsp;•&nbsp; **8-digit result path**

*EE 214 · Digital Circuits Laboratory · IIT Bombay*

<img src="images/calculator-hero.jpg" width="900" alt="Xen10 FPGA calculator hardware and seven-segment display demonstrations"/>

</div>

---

## 📑 Contents

1. [What this is](#-what-this-is)
2. [System overview](#-system-overview)
3. [Results and design parameters](#-results-and-design-parameters)
4. [Display subsystem](#-display-subsystem)
5. [Keypad interface](#-keypad-interface)
6. [Calculator datapath and control](#-calculator-datapath-and-control)
7. [Hardware demonstrations](#-hardware-demonstrations)
8. [Repository layout](#-repository-layout)
9. [Reproduction](#-reproduction)
10. [Team contributions](#-team-contributions)
11. [Report](#-report)

---

## 🚀 What this is

This project implements a four-digit decimal calculator in VHDL on the Xen10 FPGA board. It accepts two unsigned operands of up to four decimal digits through a 4×4 matrix keypad and supports addition, subtraction and multiplication.

The result is rendered on a four-digit multiplexed seven-segment display. Negative subtraction results are represented using a separate sign flag, while results requiring more than four display positions scroll across the display.

The design combines asynchronous peripheral interfacing, clock-domain-safe input sampling, FSM-based control, decimal arithmetic and display formatting.

### User interface

| Key | Function |
|---|---|
| `0`–`9` | Enter operand digits |
| `A` | Addition |
| `B` | Subtraction |
| `C` | Multiplication |
| `D` | Evaluate |
| `*` | Erase the last entered digit |
| `#` | Clear the calculation |

---

## 🏗️ System overview

```mermaid
flowchart TD
    K[4×4 Matrix Keypad] --> S[Two-register synchroniser]
    S --> F[Keypad scanning and debounce FSM]
    F --> L[Key-code lookup]
    L --> C[Calculator control FSM]
    C --> O[Operand registers and arithmetic unit]
    O --> B[Binary-to-BCD conversion]
    B --> R[Result formatter and sign handling]
    R --> M[Display buffer and scroll controller]
    M --> D[Seven-segment decoder]
    D --> H[Four-digit multiplexed display]
```

The system uses the board's 50 MHz clock. Keypad sampling, calculator control, display multiplexing and scrolling are handled by separate control logic so that display refresh continues independently of calculator activity.

---

## 📊 Results and design parameters

| Subsystem | Design parameter / demonstrated behaviour |
|---|---|
| FPGA clock | 50 MHz |
| Display | Four-digit multiplexed seven-segment |
| Display refresh counter | 50,000 cycles per digit selection |
| Scroll interval | 25,000,000 cycles (500 ms) |
| Keypad | 4×4 matrix |
| Row synchronisation | Two-register synchroniser |
| Column settling | 500 cycles (10 µs) |
| Debounce / release stability | 875,000 cycles (17.5 ms) |
| Operand width | Up to four decimal digits per operand |
| Arithmetic | Addition, subtraction and multiplication |
| Maximum product | 99,980,001 (8 decimal digits) |
| Binary-to-BCD | Shift-and-add-3 / double dabble |
| Long results | 500 ms scrolling window |

### Demonstrated calculations

| Input | Result | Display behaviour |
|---|---:|---|
| `12 + 45` | `57` | Static |
| `886 − 97` | `789` | Static |
| `12 − 899` | `−887` | Scrolling |
| `94 × 15` (after erasing final digit from 154) | `1410` | Scrolling |
| `995 × 1117` | `1,111,415` | Scrolling |

The integrated simulation also exercised the keypad scanner, calculator controller and display outputs together. The final integrated design was tested on the Xen10 board.

---

## 🔢 Display subsystem

The display subsystem was developed in two stages.

### 1. BCD display control

The FPGA drives a four-bit BCD digit code and enables one display position at a time. A refresh counter advances the selected position, while an independent scroll counter shifts the display buffer every 500 ms.

The initial scrolling sequence displays `1234567890`, with blank padding at the beginning and end of each pass.

### 2. Direct seven-segment decoding

The board's built-in BCD decoder is replaced by a custom combinational VHDL decoder. The decoder maps a four-bit symbol code to active-high `abcdefg` segment patterns, including digit, minus and blank symbols.

The refresh index selects a symbol from the display buffer; the decoder drives the shared segment lines while the corresponding digit-select output enables that position.

```mermaid
flowchart LR
    B[Display symbol buffer] --> I[Multiplex index]
    I --> X[Selected symbol]
    X --> DEC[Seven-segment decoder]
    I --> EN[One-hot digit select]
    DEC --> SEG[Shared segment lines]
    EN --> DISP[Four-digit display]
    SEG --> DISP
```

---

## ⌨️ Keypad interface

Each key connects one row to one column. The keypad controller scans columns sequentially and accepts a key only after a stable press.

1. **Synchronisation:** each asynchronous row input passes through two registers.
2. **Idle detection:** all columns are driven low; a low row indicates a possible keypress.
3. **Column scan:** one column is driven low at a time. The controller waits 500 cycles before sampling the rows.
4. **Debounce:** the detected row pattern must remain stable for 875,000 cycles (17.5 ms).
5. **Key event:** the row/column pair is decoded into a four-bit key code and `key_valid` is pulsed for one clock cycle.
6. **Release detection:** all rows must remain high for another 17.5 ms before another keypress is accepted.

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> SCAN: possible press
    SCAN --> KEY_PRESS: one row detected
    SCAN --> IDLE: no valid key
    KEY_PRESS --> DEBOUNCE
    DEBOUNCE --> IDLE: unstable pattern
    DEBOUNCE --> KEY_RELEASE: stable for 17.5 ms
    KEY_RELEASE --> KEY_RELEASE: key held / bounce
    KEY_RELEASE --> IDLE: released for 17.5 ms
```

This separates synchronisation (reducing metastability risk) from debounce filtering (rejecting mechanical contact bounce).

---

## 🧠 Calculator datapath and control

The calculator controller is an FSM that manages operand entry, operation selection, execution, correction and result display.

### Operand entry

Each accepted digit updates the current entry as:

\[
E_{\text{next}} = 10E_{\text{current}} + d
\]

A digit counter enforces the four-digit limit. Pressing `*` removes the last digit using integer division by ten.

### Arithmetic and signed subtraction

The arithmetic unit supports:

- Addition: \(A+B\)
- Subtraction: magnitude \(|A-B|\), with a separate negative flag
- Multiplication: \(A\times B\)

The largest product is:

\[
9999 \times 9999 = 99,980,001
\]

The result path therefore supports eight decimal digits, with an additional display position when a minus sign is required.

### Binary-to-BCD conversion

A combinational shift-and-add-3 (double-dabble) converter transforms the binary result magnitude into decimal digits. The formatter suppresses leading zeros, preserves a single zero for a zero result, and inserts the sign before the most significant digit when required.

### Result presentation

Results occupying at most four display positions are right-aligned. Longer results scroll through the display at 500 ms per step. The display refresh process continues independently of keypad scanning and calculator state transitions.

---

## 📷 Hardware demonstrations

The final report contains photographs of the Xen10 board, keypad, display and example calculations.

Add extracted/original demonstration images under `images/demonstrations/` and link them here once the image files are included in the repository.

---

## 📁 Repository layout

```text
.
├── README.md
├── docs/
│   └── EE214_Project_Report.pdf
├── rtl/                       # Add original VHDL source files
├── simulation/                # Add testbenches and simulator scripts
├── hardware/                  # Board setup and pin assignments
└── images/
    └── demonstrations/        # Hardware photographs and waveforms
```

> **Source availability:** The project report is included. The original VHDL source files, Quartus project files, testbenches and pin-assignment files should be added from the project submission directory. They are not reconstructed from report snippets.

---

## 🔁 Reproduction

The report documents the design and hardware verification, but this repository scaffold does not yet contain the original Quartus project or VHDL source files.

Once those files are added:

1. Open the Quartus project for the relevant task / integrated calculator.
2. Confirm the Xen10 board device and pin assignments.
3. Compile the VHDL sources.
4. Run the provided simulation testbench and compare the output with the report's examples.
5. Program the Xen10 board and verify keypad input, arithmetic and display refresh.

Exact project settings and source files should be taken from the original submission, not recreated from this documentation.

---

## 👥 Team contributions

The project was completed by **Dhruv Natu** and **Srinath Sridhar**. The report records an equal overall contribution, with ownership divided across complementary implementation tasks.

| Area | Dhruv Natu | Srinath Sridhar |
|---|---|---|
| Display buffer and scrolling | Scroll buffer, blank padding and hardware testing of the scroll sequence | Refresh / scroll counters and display controller FSM |
| Seven-segment display | Active-high `abcdefg` decoder, including minus and blank symbols | Decoder integration into the refresh path and test stream |
| Keypad | Two-register synchroniser, key-code lookup and LED test project | Column scanning FSM, debounce and release logic |
| Calculator | Arithmetic unit, binary-to-BCD converter, result formatter and scrolling | Calculator FSM for operand entry, erase, clear and execute |
| Verification | Xen10 hardware testing of example calculations | Integrated simulation testbench and timing checks |
| Report | Task 2, verification and photographs | Project description and Tasks 1 and 3 |

---

## 📄 Report

The submitted project report is included at [`docs/EE214_Project_Report.pdf`](docs/EE214_Project_Report.pdf). It contains the detailed implementation, verification discussion and hardware photographs.

---

<div align="center">

**EE 214 · Digital Circuits Laboratory · IIT Bombay**

*Keypad → control → arithmetic → decimal conversion → display.*

</div>
