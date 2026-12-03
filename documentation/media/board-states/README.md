# Board view of every state

One image per main state and washing sub-state of the controller, drawn on a photo of a Digilent Nexys 4 DDR. They are the stills of the [demo video](https://arianadaboc.github.io/washing-machine-vhdl/demo.html).

> **These are illustrations, not photos of a running board.** The design was simulated with GHDL 4.1 (VHDL-2008) from the files in `src/`, with `CLOCK_FREQ` lowered to 10 for the simulation so one washing second lasts 10 clock cycles. For each step, the simulated outputs and inputs were drawn onto the photo: lit LEDs, lit display segments and switch positions. Nothing else in the photo was changed.

## How the board is wired in the pictures

The repository has no constraints file yet, so the pictures follow the suggested mapping in section 5.5 of the documentation:

| Board | Signal |
|---|---|
| SW0 | `door_closed` |
| SW1 | `mode_auto` |
| SW4–SW2 | `preset_sel(2..0)` |
| SW6–SW5 | `temp_sel(1..0)` |
| SW8–SW7 | `speed_sel(1..0)` |
| SW9 | `prewash_btn` |
| SW10 | `extra_rinse_btn` |
| BTNU / BTNC / BTNR | `reset` / `start_btn` / `config_saved` |
| LD3–LD0 | `state_leds` |
| LD15–LD11 | water valve, heater, motor, drain valve, door lock (internal signals today; they would need top-level ports) |
| Seven-segment display | `ssd_display`, shown as the value it stands for in section 2.8 (this needs the decoder described in chapter 6) |

A switch that is on is drawn with its lever up and a small yellow mark under it. A pressed button has a yellow ring.

## Scenario

1. Manual cycle: 40 °C, 1000 rpm, extra rinse. In this first cycle `remaining_time` is still 0 (see Known limitations in the documentation), so the display shows the phase number.
2. During the spin the switches are set for program 4, Dirty Laundry. The door stays closed, so after the cycle the controller goes straight back into configuration, and the program is confirmed and started. The countdown starts at 170 s, the estimate left by the previous cycle.

## States

| # | State | LD3–LD0 | Display | Notes |
|---|---|---|---|---|
| [01](01-idle.jpg) | IDLE | `0000` | 0 | After power-up or reset, door open. Everything off. |
| [02](02-mode-select.jpg) | MODE_SELECT | `0001` | 1 | Door closed (SW0). Lasts one clock cycle. |
| [03](03-check-mode.jpg) | CHECK_MODE | `0010` | A / M | Reads SW1 (mode_auto). One clock cycle. M is drawn on two digits. |
| [04](04-auto-preset.jpg) | AUTO_PRESET | `0011` | 4 | Program number from SW4–2 (here 011, Dirty Laundry). |
| [05](05-manual-temp.jpg) | MANUAL_TEMP | `0100` | 30 | Stored temperature register, not the live switches, until BTNR saves it. |
| [06](06-manual-speed.jpg) | MANUAL_SPEED | `0101` | 800 | Stored speed code (800 rpm is the default). |
| [07](07-manual-options.jpg) | MANUAL_OPTIONS | `0110` | 0 | No option stored yet (P, r or b once saved). |
| [08](08-ready.jpg) | READY | `0111` | 0 | remaining_time, still 0 because the estimate is loaded on start. |
| [09](09-washing-fill-water.jpg) | WASHING / FILL_WATER | `1000` | countdown | Water valve (LD15). |
| [10](10-washing-pre-wash.jpg) | WASHING / PRE_WASH | `1000` | countdown | Motor (LD13). Only with prewash. |
| [11](11-washing-drain-pre.jpg) | WASHING / DRAIN_PRE | `1000` | countdown | Drain (LD12). |
| [12](12-washing-heat-water.jpg) | WASHING / HEAT_WATER | `1000` | countdown | Heater and water valve (LD14, LD15). |
| [13](13-washing-main-wash.jpg) | WASHING / MAIN_WASH | `1000` | countdown | Motor and heater (LD13, LD14). |
| [14](14-washing-drain-main.jpg) | WASHING / DRAIN_MAIN | `1000` | countdown | Drain. |
| [15](15-washing-rinse-fill.jpg) | WASHING / RINSE_FILL | `1000` | countdown | Water valve. |
| [16](16-washing-rinse.jpg) | WASHING / RINSE | `1000` | countdown | Motor. |
| [17](17-washing-extra-rinse-check.jpg) | WASHING / EXTRA_RINSE_CHECK | `1000` | 0 | One clock cycle, first (manual) cycle. |
| [18](18-washing-extra-rinse.jpg) | WASHING / EXTRA_RINSE | `1000` | 6 | Motor. First cycle, so the display shows the phase number. |
| [19](19-washing-drain-rinse.jpg) | WASHING / DRAIN_RINSE | `1000` | countdown | Drain. |
| [20](20-washing-spin.jpg) | WASHING / SPIN | `1000` | countdown | Drain; the drum speed comes from the spin decoder. |
| [21](21-washing-complete.jpg) | WASHING / COMPLETE | `1000` | 1 | Cycle over; the FSM returns to IDLE on the next clock. |
