# CoreEL Preparation

Interview and technical preparation workspace for **CoreEL Technologies** (**Design Engineer — Embedded Software**).

---

## 1. Preparation Roadmap (`CoreEL 2-Day Prep Plan.docx`)

**[CoreEL 2-Day Prep Plan.docx](./CoreEL%202-Day%20Prep%20Plan.docx)** organizes preparation into two focused days (covering technical prep plus aptitude, logical, and verbal practice):

- **Day 1 (Core Gaps & Protocols):** Linux & general OS concepts, Linux device drivers, CAN, RS-232/RS-485, and embedded communication protocols (I2C, SPI, UART, Push-Pull/Open-Drain), plus revision of C/Embedded C/C++ and RTOS (FreeRTOS, IPC, interrupt priorities).
- **Day 2 (Networking, Consolidation & Interview Readiness):** TCP/UDP network programming, core engineering subjects, project walkthroughs, and interview readiness.

---

## 2. Repository Structure

```text
CoreEL_preperation/
├── README.md
├── CoreEL 2-Day Prep Plan.docx
└── Embedded_communication_protocols/
    ├── Push_Pull_and_Open_Drain_Study_Notes.txt
    ├── RS485_Explained_ebook.pdf
    ├── I2C/
    │   └── I2C_Study_Notes.txt
    ├── RS-232/
    │   └── RS232_Study_Notes.txt
    ├── SPI/
    │   └── SPI_Complete_Study_Notes.txt
    └── UART/
        └── UART_Study_Notes.txt
```

---

## 3. Study Modules (Block-Level Breakdown)

### GPIO Output Stages — Push-Pull vs. Open-Drain
- **File:** [Push_Pull_and_Open_Drain_Study_Notes.txt](./Embedded_communication_protocols/Push_Pull_and_Open_Drain_Study_Notes.txt)
- **Focus:** How the MCU output data register (`ODR`) and output driver stage control physical pins.
- **Key Blocks Covered:**
  - **Push-Pull:** Complementary PMOS/NMOS transistors actively drive both HIGH and LOW; fast rising edges; ideal for single-driver lines (GPIO control, SPI, chip-select, clocks).
  - **Open-Drain:** NMOS pulls LOW and releases to Hi-Z for HIGH via an external pull-up resistor; prevents bus contention on shared lines and enables wired-AND logic (essential for I2C).
  - **Practical Notes:** Bus conflict analysis, electrical considerations, project examples, and interview Q&A.

### I2C (Inter-Integrated Circuit)
- **File:** [I2C_Study_Notes.txt](./Embedded_communication_protocols/I2C/I2C_Study_Notes.txt)
- **Focus:** Synchronous, multi-device, two-wire serial bus (`SDA` and `SCL`) using open-drain signaling.
- **Key Blocks Covered:**
  - **Framing & Addressing:** `START` / `STOP` conditions, 7-bit target addressing + `R/W` bit (`0` = Write, `1` = Read), and 9th-clock `ACK` / `NACK`.
  - **Bus Behavior:** Typical read/write sequences, clock stretching, and open-drain pull-up resistor requirements.
  - **Implementation Examples:** STM32 sharing one bus between a `MAX30102` pulse-oximeter and `SSD1306` OLED, plus Arduino `Wire` bus scanner and register-read examples.

### SPI (Serial Peripheral Interface)
- **File:** [SPI_Complete_Study_Notes.txt](./Embedded_communication_protocols/SPI/SPI_Complete_Study_Notes.txt)
- **Focus:** High-speed, synchronous, full-duplex serial communication (`SCLK`, `MOSI`, `MISO`, `CS/SS`).
- **Key Blocks Covered:**
  - **Core Mechanism:** Master/slave shift-register exchange for simultaneous transmit and receive, plus active-low/active-high `CS` handling.
  - **Clocking Modes:** `CPOL` (clock polarity) and `CPHA` (clock phase) defining the four SPI modes.
  - **Topologies:** Standard multi-slave (individual `CS` lines) vs. daisy-chain topology (clock-pulse calculation, data movement, shift register vs. output latch).
  - **Applications & Prep:** Real-life use cases, common interview questions, and quick revision.

### UART (Universal Asynchronous Receiver/Transmitter)
- **File:** [UART_Study_Notes.txt](./Embedded_communication_protocols/UART/UART_Study_Notes.txt)
- **Focus:** Asynchronous point-to-point serial communication without a shared clock line.
- **Key Blocks Covered:**
  - **Wiring & Line States:** Crossed `TX` ↔ `RX` with common `GND`; Idle HIGH, Start bit LOW, Stop bit HIGH.
  - **Timing & Framing:** Baud rate and bit-time calculation ($T_{\text{bit}} = 1 / \text{baud}$), LSB-first transmission, `8N1` frame structure, and start/stop synchronization.
  - **Error Checking & Mismatches:** Hardware parity calculation/verification, status error flags, common configurations, and failure modes when settings mismatch.

### RS-232 (Recommended Standard 232)
- **File:** [RS232_Study_Notes.txt](./Embedded_communication_protocols/RS-232/RS232_Study_Notes.txt)
- **Focus:** Point-to-point physical-layer electrical interface standard for asynchronous serial communication (distinct from the UART framing peripheral).
- **Key Blocks Covered:**
  - **Voltage Levels & Noise Margin:** Bipolar signaling (`-3 V` to `-15 V` = Logic 1/Mark, `+3 V` to `+15 V` = Logic 0/Space), improved noise margin over TTL/CMOS UART, and single-ended vulnerability to ground-potential shifts.
  - **Hardware & Wiring:** DB-9 pinout, straight-through vs. null-modem cabling, and MCU interfacing via `MAX232`/`MAX3232` charge-pump transceivers.
  - **Electrical Limits & Differential Concepts:** Practical `~15 m` guideline (`~2500 pF` max capacitance), differential signalling (`Vdiff = VA - VB`), common-mode noise rejection, `VCM = (VA + VB) / 2`, RS-485 `-7 V <= VCM <= +12 V` range with worked ground-shift example, galvanic isolation, RS-232 vs. RS-485 comparison, interview Q&A, and quick revision.

### RS-485 Reference
- **File:** [RS485_Explained_ebook.pdf](./Embedded_communication_protocols/RS485_Explained_ebook.pdf)
- **Focus:** Reference eBook covering differential serial communication over RS-485.

---

## 4. Target Topic Checklist

| Domain | Topics |
| :--- | :--- |
| **Programming** | C, Embedded C, C++ |
| **Communication Protocols** | I2C, SPI, UART / RS-232, RS-485, CAN |
| **OS & Device Drivers** | Linux / general OS concepts, Linux device drivers, RTOS (FreeRTOS, IPC, interrupt priorities) |
| **Networking** | TCP/UDP network programming |

---

**The CHASE Continues**
