# Configurable UART RTL Design & Verification

A synthesizable, modular UART transmitter/receiver written in Verilog HDL, with a portable self-checking SystemVerilog testbench and optional SVA checker.

## Features

- Separate TX and RX RTL modules and a top-level integration wrapper.
- Compile-time configurable clock frequency, baud rate, data width (5–9), parity (none/even/odd), and stop bits (1 or 2).
- LSB-first UART framing; idle/stop high and start low.
- Two-flop synchronizer on the asynchronous RX input.
- RX start-bit qualification at the half-bit point and data sampling at bit centers.
- Parity and framing error flags; `rx_valid` and `tx_done` are one-clock pulses.
- Portable directed plus pseudo-random loopback regression, scoreboard comparison, and scenario counters.
- Optional SystemVerilog Assertions for QuestaSim/VCS.

## RTL parameters

| Parameter | Meaning | Default |
|---|---|---:|
| `CLK_FREQ` | Input clock frequency in Hz | 50,000,000 |
| `BAUD_RATE` | UART baud rate in bits/s | 115,200 |
| `DATA_BITS` | Payload width, valid range 5..9 | 8 |
| `PARITY_MODE` | 0=None, 1=Even, 2=Odd | 0 |
| `STOP_BITS` | Stop-bit count, valid values 1 or 2 | 1 |

The integer divider is `CLKS_PER_BIT = CLK_FREQ / BAUD_RATE`. The actual baud rate is therefore `CLK_FREQ / floor(CLK_FREQ/BAUD_RATE)`; choose clock/baud combinations with acceptably small divider error. `CLKS_PER_BIT` must be at least 2.

## Interface summary

- TX: pulse `tx_start` for one rising edge while `tx_busy=0`; present `tx_data` at that edge. `tx_serial` idles high; `tx_done` pulses after the stop interval.
- RX: connect serial input to `rx_serial`. `rx_valid` pulses when a complete frame is received; `rx_data` holds the payload. `parity_error` and `framing_error` describe the most recently completed frame and clear when a new start is detected.
- Reset: active-low asynchronous `rst_n`.

## Quick start: open-source flow

Install Icarus Verilog and GTKWave, then from this directory:

```sh
make sim
# or
./scripts/run_iverilog.sh

# Full 30-configuration sweep (width 5..9, parity none/even/odd, stop bits 1/2)
./scripts/run_matrix.sh

# Open waveform after simulation
 gtkwave build/uart_system.vcd
```

The testbench uses a 10 MHz clock and 1 Mbaud to keep simulation short. It instantiates an 8-data-bit, even-parity, two-stop-bit configuration. Change the localparams in `tb/uart_system_tb.sv` to exercise other supported frame formats.

## Commercial simulator flows

### QuestaSim / ModelSim

From the `scripts` directory, run:

```tcl
do run_questa.do
```

### Synopsys VCS

From the project root:

```sh
./scripts/run_vcs.sh
```

The `formal/uart_sva.sv` checker is enabled by the supplied commercial-simulator scripts using `ENABLE_SVA`; it uses standard concurrent assertions. If your simulator/license configuration separates assertion support, compile it as a separate verification step.

## Suggested regression matrix

| Test | Data / condition | Expected result |
|---|---|---|
| Reset | Assert/deassert reset | TX idle high; no valid RX |
| Basic | `00`, `FF`, `AA`, `55` | Exact data match |
| Directed | `A5`, `3C` | Exact data match |
| Random | At least 24 random payloads | Exact data match |
| Parity | Run with `PARITY_MODE=0/1/2` | No parity error for legal frame |
| Width | Run with `DATA_BITS=5..9` | Correct payload width and value |
| Stop bits | Run with `STOP_BITS=1/2` | Valid frame completion |
| Back-to-back | Consecutive TX requests | No lost frame |
| Error injection | Corrupt parity or stop bit on an external RX stimulus | Corresponding error flag |

The included loopback regression directly checks the selected default test configuration. The matrix script runs all 30 combinations of supported payload width, parity mode and stop-bit count. External RX error-injection tests are still required before claiming full verification sign-off.

## Important engineering notes / known scope

1. This is a compact educational UART IP baseline, not a bus-mapped peripheral. FIFO, interrupt, RTS/CTS, programmable runtime registers and 16x majority-vote oversampling are not included.
2. TX and RX use the same compile-time clock/baud parameters. For two physically independent endpoints, instantiate each endpoint with its own local clock/baud settings.
3. RX synchronizes the asynchronous pin and samples near bit centers; it does not implement majority voting. Validate tolerance against the target clock error and baud mismatch.
4. The testbench contains portable scenario counters rather than IEEE covergroups, because Icarus Verilog does not implement all commercial SystemVerilog coverage features. Add covergroups in a simulator-supported extension if required.
5. Do not report simulation, synthesis, timing closure, or FPGA implementation as completed until the corresponding tool logs and results have actually been generated.

## Project tree

```text
rtl/       uart_tx.v, uart_rx.v, uart_top.v
tb/        uart_system_tb.sv
formal/    uart_sva.sv
scripts/   open-source, QuestaSim, and VCS run scripts
docs/      design and verification notes
```

## External learning references

See `docs/references.md`. Third-party repositories are learning references; this implementation is independently structured and should be reviewed, simulated, and adapted by the project team.

A modular, synthesizable **Universal Asynchronous Receiver-Transmitter (UART)** implemented in Verilog RTL, paired with an automated verification suite, live interactive loopback runner (`demo.py`), Yosys gate-level schematic generation, and GTKWave waveform inspection.

---

## Key Features

* **Configurable Serial Framing:** Parameterized data width (`DATA_BITS`, default 8-bit), start bit (`0`), stop bit (`1`), and oversampled baud-rate tick generation.
* **Full-Duplex TX/RX Architecture:** Independent transmit (`uart_tx`) and receive (`uart_rx`) finite-state machines supporting simultaneous serial transmission and reception.
* **Interactive CLI Verification (`demo.py`):** Menu-driven Python wrapper supporting live ASCII text and hexadecimal loopback testing, automated regression runs, RTL synthesis, and waveform viewing.
* **End-to-End Open-Source EDA Flow:** Authored in VS Code with HDL/Python extensions and simulated/synthesized inside a dedicated Kali Linux VirtualBox environment using Icarus Verilog (`iverilog`/`vvp`), Yosys, NetlistSVG, and GTKWave.

---

## Development Environment & Virtual Machine Architecture

### 1. Code Authoring & VS Code Extensions
* **Editor:** Visual Studio Code (Latest Release)
* **Installed Extensions:**
  * **Verilog-HDL / SystemVerilog / Bluespec SystemVerilog:** Syntax highlighting, linting, module instantiation, and port auto-completion for Verilog RTL files.
  * **VHDL (VHDL-2008 Language Support):** Syntax highlighting, structural entity/architecture checking, and signal navigation for cross-project HDL compatibility.
  * **Python (Microsoft Python & Pylance):** IntelliSense, syntax highlighting, and debugging support for the `demo.py` interactive testbench runner.
  * **UI & Syntax Theme Enhancements:** Enhanced dark color theme and bracket-pair/icon extensions for clear readability across multi-file RTL and Python workspaces.

### 2. Virtualization & Linux Environment Setup
* **Hypervisor:** Oracle VM VirtualBox (Latest Release)
* **Guest Operating System:** Kali Linux (64-bit Debian-based image)
* **Allocated Virtual Machine Specifications:**
  * **Processor:** 4 Virtual CPU Cores (for fast parallel RTL compilation and synthesis)
  * **Storage:** 30 GB Virtual Hard Disk (VDI)
  * **Display / Video Memory:** 128 MB VRAM (for smooth GTKWave waveform rendering and SVG schematic inspection)

### 3. Installed EDA & Verification Toolchain (Inside Kali Linux)
| Tool | Purpose |
| :--- | :--- |
| **Yosys** (via OSS CAD Suite) | RTL logic synthesis engine generating gate-level JSON netlists (`uart_netlist.json`) |
| **GHDL** (via OSS CAD Suite) | Open-source VHDL-2008 analyzer and simulator installed alongside Yosys for multi-HDL verification |
| **Icarus Verilog (`iverilog` & `vvp`)** | Verilog RTL compiler and simulation runtime engine |
| **GTKWave** | Digital waveform viewer for inspecting `.vcd` serial frames (`clk`, `tx`, `rx`, baud ticks, FSM states) |
| **NetlistSVG & Graphviz** | Converts synthesized Yosys JSON netlists into visual SVG circuit schematics (`uart_schematic.svg`) |
| **Python 3 & Git** | Runs the interactive `demo.py` CLI verification runner and manages repository version control |

---

## Repository Structure

### 1. Core RTL Design (Verilog)
| Component | Role |
| :--- | :--- |
| `baud_gen.v` / Baud Generator | Divides the system clock to generate 16× oversampling ticks for accurate bit-center sampling |
| `uart_tx.v` / Transmitter FSM | Serializes parallel input bytes (`tx_data`) into start, data (LSB-first), and stop bits on `tx` |
| `uart_rx.v` / Receiver FSM | Detects falling-edge start bits, oversamples incoming `rx` lines, and reconstructs `rx_data` |
| `uart_top.v` / Top-Level Wrapper | Connects the baud generator, transmitter, and receiver into a unified UART transceiver interface |

### 2. Verification & Automation Tools
| File / Tool | Purpose |
| :--- | :--- |
| `tb/` / Testbenches | Directed and self-checking Verilog testbenches validating single-byte, multi-byte, and loopback transfers |
| `demo.py` | Interactive CLI menu for live Text/Hex UART loopback simulation, regression runs, schematics, and GTKWave |
| `Makefile` | Automates `iverilog` compilation, regression matrix execution, and build artifact cleanup |

---

## Step-by-Step Setup & Execution Guide (Kali Linux)

### 1. Configure OSS CAD Suite (`yosys` & `ghdl`) and System EDA Packages
```bash
echo 'export PATH="$HOME/opt/oss-cad-suite/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

sudo apt update
sudo apt install -y git iverilog gtkwave graphviz python3 nodejs npm
sudo npm install -g netlistsvg

yosys -V && ghdl -v && iverilog -V && gtkwave --version && netlistsvg --version
2. Clone the Repository & Launch the Interactive Demo
Bash
git clone [https://github.com/ARYANKR007/Complete-UART-RTL-Design-Verification-Project.git](https://github.com/ARYANKR007/Complete-UART-RTL-Design-Verification-Project.git)
cd Complete-UART-RTL-Design-Verification-Project
python3 demo.py
Plaintext
==================================================
 UART RTL Design & Verification Demo
==================================================
  1. Live UART Loopback Demo (Text / Hex)
  2. Run Repo Verification (make sim / matrix)
  3. Generate Architecture Schematic (Yosys)
  4. Open Waveform Viewer (GTKWave)
  5. Quit
Option 1 (Live UART Loopback Demo): Type custom ASCII text or hex bytes to generate a loopback stimulus, compile with iverilog, simulate via vvp, and verify matching TX/RX output bytes.

Option 2 (Run Repo Verification): Runs the full automated verification test matrix.

Option 3 (Generate Architecture Schematic): Synthesizes the Verilog modules using Yosys and renders uart_schematic.svg via NetlistSVG.

Option 4 (Open Waveform Viewer): Opens the .vcd simulation dump in GTKWave to inspect clock edges, start/stop bits, and data framing.

Manual Command-Line Simulation & Synthesis
Bash
# Compile and simulate RTL + Testbench
iverilog -o uart_sim rtl/*.v tb/*.v
vvp uart_sim

# Inspect VCD waveforms
gtkwave *.vcd &

# Synthesize RTL netlist with Yosys and render SVG schematic
yosys -p "read_verilog rtl/*.v; hierarchy -auto-top; proc; opt; write_json uart_netlist.json"
netlistsvg uart_netlist.json -o uart_schematic.svg
