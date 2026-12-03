# Washing Machine Controller in VHDL

[![Watch the washing machine controller demo](documentation/media/demo-banner.svg)](https://arianadaboc.github.io/washing-machine-vhdl/demo.html)

<p align="center">
  <a href="https://arianadaboc.github.io/washing-machine-vhdl/demo.html"><b>Watch the demo</b></a> (1:59, plays in the browser)
  &nbsp;·&nbsp;
  <a href="documentation/documentation.pdf"><b>Project documentation (PDF)</b></a>
</p>

A digital **washing machine controller** for FPGA, written in VHDL as a set of **finite state machines**. It supports automatic programs and a manual mode with configurable temperature, spin speed, prewash and extra rinse, and shows the remaining time and the current state on a seven-segment display and LEDs.

📄 **[Read the project documentation (PDF)](documentation/documentation.pdf)**: specification, state diagrams, timing, module reference, user manual and known limitations. It opens directly in the browser.

## Demo

[![Demo: a Nexys 4 DDR board showing the controller's LEDs, display and switches during a simulated wash](documentation/media/demo-preview.gif)](https://arianadaboc.github.io/washing-machine-vhdl/demo.html)

▶️ **[Watch the full demo video (1:59)](https://arianadaboc.github.io/washing-machine-vhdl/demo.html)** in the browser, or [download the MP4](documentation/media/demo.mp4): a manual cycle, then the Dirty Laundry program, shown on a Nexys 4 DDR board: state LEDs, actuator LEDs, seven-segment display, switches and buttons.

> The video is an **illustration generated from a GHDL simulation** of the unchanged design in `src/`, not a recording of real hardware. The simulated outputs are drawn onto a photo of the board, following the suggested wiring in section 5.5 of the documentation.

🖼️ **[Board view of every state](documentation/media/board-states/)**: one image per main state and washing sub-state.

<p align="center">
  <img src="documentation/media/board-states/05-manual-temp.jpg" width="49%" alt="MANUAL_TEMP on the board">
  <img src="documentation/media/board-states/13-washing-main-wash.jpg" width="49%" alt="MAIN_WASH on the board">
</p>

---

## Features

- **Automatic mode** with 5 built-in programs
- **Manual mode**: choose temperature, spin speed, prewash and extra rinse yourself
- **Door safety**: the cycle only starts with the door closed, and the door stays locked while washing
- Shortened phase durations (seconds instead of minutes), so a full cycle can be demonstrated on the board
- Full washing sequence: fill → prewash → heat → main wash → rinse → (extra rinse) → spin → complete
- **Remaining time** calculated from the chosen settings and counted down every second
- Spin in four phases (start, full speed, medium speed, slowing down) driven by the remaining time
- Seven-segment display and status LEDs
- Global reset back to idle at any time

## Automatic programs

| `preset_sel` | Program | Temperature | Spin speed | Prewash | Extra rinse |
|---|---|---|---|---|---|
| `000` | Quick Wash | 30 °C | 1200 rpm | – | – |
| `001` | Shirts | 60 °C | 800 rpm | – | – |
| `010` | Dark Colors | 40 °C | 1000 rpm | – | ✔ |
| `011` | Dirty Laundry | 40 °C | 1000 rpm | ✔ | – |
| `100` | Antiallergenic | 90 °C | 1200 rpm | – | ✔ |

In manual mode, `temp_sel` picks 30 / 40 / 60 / 90 °C (`00`–`11`) and `speed_sel` picks 800 / 1000 / 1200 rpm (`00`–`10`).

## State machines

**Main controller**

```text
IDLE → MODE_SELECT → CHECK_MODE ─┬─ auto ──► AUTO_PRESET ─────────────────────────────┐
                                 └─ manual ► MANUAL_TEMP → MANUAL_SPEED → MANUAL_OPTIONS ┤
                                                                                        ▼
                                                                         READY → WASHING → IDLE
```

**Washing sub-states**

```text
FILL_WATER → PRE_WASH → DRAIN_PRE → HEAT_WATER → MAIN_WASH → DRAIN_MAIN
          → RINSE_FILL → RINSE → EXTRA_RINSE_CHECK → [EXTRA_RINSE] → DRAIN_RINSE → SPIN → COMPLETE
```

Prewash and extra rinse are skipped when they're not enabled. When the cycle completes, the door unlocks and the controller returns to `IDLE`.

| Sub-state | Duration | Active outputs |
|---|---|---|
| `FILL_WATER` | 5 s | water valve |
| `PRE_WASH` *(optional)* | 10 s | motor |
| `DRAIN_PRE` *(optional)* | 3 s | drain |
| `HEAT_WATER` | 8 s | heater, water valve |
| `MAIN_WASH` | 20 s | motor, heater |
| `DRAIN_MAIN` | 3 s | drain |
| `RINSE_FILL` | 5 s | water valve |
| `RINSE` | 10 s | motor |
| `EXTRA_RINSE` *(optional)* | 10 s | motor |
| `DRAIN_RINSE` | 3 s | drain |
| `SPIN` | until the remaining time runs out | drain, motor via spin decoder |

## Interface (top-level entity `main`)

| Port | Dir | Width | Description |
|---|---|---|---|
| `clk` | in | 1 | 100 MHz system clock |
| `reset` | in | 1 | Global reset to `IDLE` |
| `start_btn` | in | 1 | Starts the cycle |
| `door_closed` | in | 1 | Door sensor |
| `mode_auto` | in | 1 | `1` = automatic, `0` = manual |
| `preset_sel` | in | 3 | Automatic program |
| `temp_sel` | in | 2 | Manual temperature |
| `speed_sel` | in | 2 | Manual spin speed |
| `prewash_btn` | in | 1 | Enables prewash (manual) |
| `extra_rinse_btn` | in | 1 | Enables extra rinse (manual) |
| `config_saved` | in | 1 | Confirms the current setting |
| `ssd_display` | out | 8 | Value shown on the seven-segment display |
| `state_leds` | out | 4 | Code of the current main state |

The actuator signals (`water_valve`, `heater`, `motor_on`, `drain_valve`, `door_lock`) are internal to the signal handler and can be watched in simulation.

## Design structure

```text
main (top level)
├── state_transition_module   main FSM: mode selection and configuration flow
├── signal_handler_module     washing sub-states, timers, actuators (motor, valves, heater, door lock)
├── spin_decoder_module       spin phase and speed decoding
└── display_controller_module seven-segment display and status LEDs
washing_machine_pkg           shared types, constants, time calculation and counter helpers
```

## Repository layout

```text
src/             synthesizable RTL design
tb1/             testbenches (main, state transitions, signal handler, spin, display)
documentation/   project documentation (PDF) and its HTML source
```

## Simulation and synthesis

1. Create a new project in **Xilinx Vivado** and add the files from `src/` as design sources.
2. Add the files from `tb1/` as simulation sources and set the testbench you want (for example `tb_main`) as top.
3. Run **Behavioral Simulation** to watch the transitions from `IDLE` to `COMPLETE`.
4. For hardware, set `main` as the top module, add a constraints file (`.xdc`) for your board, then synthesise, implement and generate the bitstream.

> The timers assume a 100 MHz clock (`CLOCK_FREQ` in `washing_machine_pkg.vhd`). Change it to match your board, or lower it temporarily to watch a whole cycle quickly in simulation.

## Documentation

The full documentation is in [`documentation/documentation.pdf`](documentation/documentation.pdf). It covers the specification, the black box and CU/EU split, both state machines with diagrams, the spin sequence, timing and program duration, display codes, every module, the testbenches, a user manual for the board and a list of known limitations with possible improvements. It also includes diagrams taken from a simulation of the design: the measured length of every program, a full-cycle waveform, the spin phases against the countdown, the cascaded counters, the configuration handshake at clock level and a suggested board wiring.

The PDF is generated from [`documentation/source/documentation.html`](documentation/source/documentation.html). To update it, edit the HTML and print it to PDF from a browser (A4, background graphics on).
