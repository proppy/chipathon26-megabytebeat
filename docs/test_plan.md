# Post-Silicon Bring-Up & Characterization Test Plan — `MegaBytebeatChipathon`

**Project**: `MegaBytebeatChipathon`  
**Team**: `no-team` (Discord: `proppy`)  
**Target Technology**: GlobalFoundries GF180MCU D (`180 nm`, `5.0 V`, `gf180mcu_fd_sc_mcu7t5v0`)  
**Package / Pad Count**: IEEE SSCS Chipathon 2026 (`20` pads, `1` power/ground domain)  
**Verified Signoff Baseline**: CI Run [`49865806555`](https://github.com/proppy/ttgf-megabytebeat/actions/runs/49865806555) (`proppy/ttgf-megabytebeat`, commit `7aed0bc`)

---

## 1. Architecture & Verified Signoff Summary

`MegaBytebeatChipathon` is a self-contained 5.0 V mixed-signal 24-track algorithmic bytebeat audio synthesizer macro (`896.00 × 760.48 µm`):

- **Clocking (`8.000 MHz` external `clk` → dual ICG divider)**:
  - `u_clk_div` (`ClkDiv250`) divides `8.000 MHz` via two positive-edge integrated clock-gating cells (`gf180mcu_fd_sc_mcu7t5v0__icgtp_4`):
    - `gclk_adc = clk / 25 = 320.000 kHz` → drives the 5-channel 8-bit ramp ADC controller (`u_adc_ramp_8b`), refreshing all 5 ADC channels simultaneously at `320.000 kHz / 256 = 1.250 kHz` (`800 µs` period).
    - `gclk = clk / 250 = 32.000 kHz` (half-phase staggered `1.50 µs` from `gclk_adc` for clean synchronous transfer) → drives the 9 input synchronizers and the 24-track bytebeat synthesizer (`u_megabytebeat`), latching a new 8-bit audio sample every 4 ticks (`32.000 kHz / 4 = 8.000 kHz` exact PCM sample rate).
- **Digital Synthesis & Controls (`227` DFFs)**:
  - 24 bytebeat tracks (`0..21` musical anthology + Track `22` DMM sawtooth ramp + Track `23` DMM DC staircase).
  - Track addressing: `active_track = (base_track + needle_track) mod 24`, where `base_track` steps via `track_up`/`track_down` (both high resets to `0`) and `needle_track` adds a centered 1V/Oct semitone offset from `ua[4]` when `needle_en = 1`.
  - Transport & grain control: free-run (`step_mode = 0`) or external grain-step (`step_mode = 1`, rising edge on `step_in` advances `t` by the selected grain length from `{64, 96, 192, 256, 384, 768, 1280, 1792}` samples; `grain_up`/`grain_down` step `grain_sel`, both high resets to default `3` = `256` samples; `t_reset = 1` resets phase `t = 0`).
- **Analog Blocks (`6` hard macros along South edge at `y = 47.04 µm`)**:
  - `5× sc_adc_ramp_1ch_8b` (`ua[3:0]` = 4× 8-bit CV parameters `a..d`; `ua[4]` = 8-bit 1V/Oct Track Needle): internal 8-bit poly-resistor R-2R ramp generator + `20 kΩ` summing resistor + 3-stage CMOS comparator (`aoi21_1 → inv_1 → buf_2`). Clamped cleanly to `0 V` whenever `ena = 0` or the corresponding enable (`adc_en` / `needle_en`) is `0`.
  - `1× r2r_ladder_8bit` (`ua[5]` = 8-bit audio DAC): passive `ppolyf_u_1k_6p0` R-2R ladder (`R ≈ 20.8 kΩ` output impedance) driven by 9 pinned `clkbuf_20` drivers. Clamped to `0 V` when `ena = 0` or `rst_n = 0`.

### Verified Pre-Tapeout Signoff Metrics (Run `49865806555`)

| Category | Corner / Scope | Verified Result |
|---|---|---|
| **Die / Core / Utilization** | `MegaBytebeatChipathon` | `896.00 × 760.48 µm` (`681,390 µm²`), core `582,992 µm²`, `63.48%` total (`61.83%` stdcell), `21,126` stdcells, `6` analog macros, `227` DFFs (`223` `dffq_*` + `4` `dffrnq_1`) |
| **On-Chip Decap** | `fillcap_{4,8,16,32,64}` | `4,119` / `2,540` / `1,452` / `354` / `18` (`18,127` 4-track units = **`93.90 pF`**) |
| **9-Corner STA (Setup / Hold)** | `max_ss_125C_4v50` (worst setup) | Setup WS **`+75.7848 ns`**, Hold WS `+1.6421 ns`, `0` violations |
| **9-Corner STA (Setup / Hold)** | `min_ff_n40C_5v50` (worst hold) | Hold WS **`+0.3562 ns`**, Setup WS `+99.7594 ns`, `0` violations |
| **9-Corner STA (All 9 Corners)** | `min/nom/max × ss/tt/ff` | **`0`** Setup, **`0`** Hold, **`0`** Max-Cap, **`0`** Max-Slew, **`0`** Max-Fanout |
| **Static IR Drop** | `nom_ss_125C_4v50` (`40,527` nodes) | `VDD` worst drop **`18.49 mV`** (`min 4.4815 V`, avg `2.83 mV`); `VSS` worst rise **`17.98 mV`** (`max 0.0180 V`, avg `3.06 mV`); `0` grid violations |
| **Physical Verification** | DRC / LVS / XOR / Antenna | `0` Magic DRC, `0` KLayout DRC (`decks=all,-cup,-density,-dummy`), `0` Illegal Overlaps, `0` XOR, `0` Antenna (`0` nets / `0` pins), `0` LVS (LibreLane + flattened zero-blackbox Netgen LVS `Circuits match uniquely.`) |
| **Formal & Simulation** | LEC / SEC / GL / SDF / AMS | Kepler Formal LEC+SEC PASS; Verilator + Icarus 4-state + `max_ss`/`min_ff` SDF + `ngspice` AMS co-sim PASS |

---

## 2. Complete 20-Pad Pinout & Fixed Pad-Control Configuration

Every digital input pad (`clk` + 11 `input_cmos`) has its own dedicated `(* keep *)` `tieh + buf_4` (`<name>_PD = 1`) and `tiel + buf_4` (`<name>_PU = 0`) macro control output, enabling weak pull-down (`PD = 1, PU = 0`) on all 12 digital inputs:

| # | Pin Name | `info.yaml` `io_type` | Pad Cell | Fixed `PD` / `PU` | Direction | Function & Default Floating State |
|---:|---|---|---|---|---|---|
| 1 | `VDD` | `power` | `gf180mcu_fd_io__dvdd` | — | Power | `5.00 V ± 1%` regulated mixed-signal supply |
| 2 | `VSS` | `ground` | `gf180mcu_fd_io__dvss` | — | Ground | `0 V` reference ground |
| 3 | `clk` | `input_schmitt` | `gf180mcu_fd_io__in_s` | `PD=1, PU=0` | In | `8.000 MHz` CMOS master clock (`0–5 V`, Schmitt hysteresis); weak pull-down |
| 4 | `rst_n` | `input_cmos` | `gf180mcu_fd_io__in_c` | **`PD=1, PU=0`** | In | **Active-LOW reset.** Weak pull-down holds macro safely in reset when floating; **MUST be externally driven HIGH (`5 V`) to run** after the mandatory POR pulse (§4) |
| 5 | `ena` | `input_cmos` | `gf180mcu_fd_io__in_c` | `PD=1, PU=0` | In | Active-HIGH macro enable (`0` = standby, clocks gated, DAC & ADCs clamped to `0 V`) |
| 6 | `adc_en` | `input_cmos` | `gf180mcu_fd_io__in_c` | `PD=1, PU=0` | In | `0` = canonical fixed track defaults (`ua[3:0]` clamped); `1` = live 8-bit CV parameters on `ua[3:0]` |
| 7 | `needle_en` | `input_cmos` | `gf180mcu_fd_io__in_c` | `PD=1, PU=0` | In | `0` = digital `base_track` only (`ua[4]` clamped); `1` = add 1V/Oct Track Needle transpose from `ua[4]` |
| 8 | `track_up` | `input_cmos` | `gf180mcu_fd_io__in_c` | `PD=1, PU=0` | In | Rising edge increments `base_track` (`0→1→…→23→0`); hold HIGH with `track_down` to reset `base_track = 0` |
| 9 | `track_down` | `input_cmos` | `gf180mcu_fd_io__in_c` | `PD=1, PU=0` | In | Rising edge decrements `base_track` (`0→23→…→1→0`); hold HIGH with `track_up` to reset `base_track = 0` |
| 10 | `step_in` | `input_cmos` | `gf180mcu_fd_io__in_c` | `PD=1, PU=0` | In | Rising edge advances phase `t` by 1 grain (`GRAIN_LENS[grain_sel]`) when `step_mode = 1` |
| 11 | `step_mode` | `input_cmos` | `gf180mcu_fd_io__in_c` | `PD=1, PU=0` | In | `0` = free-run (`t` increments at `8.000 kHz`); `1` = external grain-step mode (loops current grain until `step_in`) |
| 12 | `t_reset` | `input_cmos` | `gf180mcu_fd_io__in_c` | `PD=1, PU=0` | In | Active-HIGH synchronous reset of phase counter `t` and grain offset to `0` |
| 13 | `grain_up` | `input_cmos` | `gf180mcu_fd_io__in_c` | `PD=1, PU=0` | In | Rising edge increases `grain_sel` (saturates at `7` = `1792`); hold HIGH with `grain_down` to reset to `3` (`256`) |
| 14 | `grain_down` | `input_cmos` | `gf180mcu_fd_io__in_c` | `PD=1, PU=0` | In | Rising edge decreases `grain_sel` (saturates at `0` = `64`); hold HIGH with `grain_up` to reset to `3` (`256`) |
| 15 | `ua[0]` | `analog` | `gf180mcu_fd_io__asig_5p0` | — | Analog In | 8-bit CV Ramp ADC channel `a` (`0–5 V`, requires external buffer — §5) |
| 16 | `ua[1]` | `analog` | `gf180mcu_fd_io__asig_5p0` | — | Analog In | 8-bit CV Ramp ADC channel `b` (`0–5 V`, requires external buffer — §5) |
| 17 | `ua[2]` | `analog` | `gf180mcu_fd_io__asig_5p0` | — | Analog In | 8-bit CV Ramp ADC channel `c` (`0–5 V`, requires external buffer — §5) |
| 18 | `ua[3]` | `analog` | `gf180mcu_fd_io__asig_5p0` | — | Analog In | 8-bit CV Ramp ADC channel `d` (`0–5 V`, requires external buffer — §5) |
| 19 | `ua[4]` | `analog` | `gf180mcu_fd_io__asig_5p0` | — | Analog In | 8-bit 1V/Oct Track Needle ADC (`0–5 V`, `83.33 mV/semitone`, requires external buffer — §5) |
| 20 | `ua[5]` | `analog` | `gf180mcu_fd_io__asig_5p0` | — | Analog Out | 8-bit R-2R Audio DAC output (`0–5 V`, `20.8 kΩ` `R_out`, **mandatory high-Z buffer — §5**) |

> **Important `rst_n` Note**: Because `rst_n_PD = 1` and `rst_n_PU = 0`, an unconnected `rst_n` pad pulls itself LOW and keeps the synthesizer cleanly held in reset (`0 V` on `ua[5]`). The test board MUST actively drive `rst_n` (via MCU GPIO or push-button + `10 kΩ` pull-up to `VDD` with RC reset supervisor) rather than leaving it floating.

---

## 3. Power Supply, Current Budget, Decoupling & ESD Sequencing (`V3-BRINGUP-P1-1`)

- **Supply Voltage**: **`VDD = 5.00 V ± 1%`** (`4.95–5.05 V`) from a clean low-noise LDO or bench linear supply (`VSS = 0 V`). Because both the R-2R DAC and all 5 ramp ADCs are ratiometric to `VDD` and the comparator trip threshold `V_M` tracks `VDD`, tight regulation keeps 1V/Oct Track Needle drift well below `±1/4` semitone.
- **Estimated Current Budget (5.00 V, 25 °C)**:
  - Standby (`ena = 0`, `clk` running or halted): `< 10 µA` static leakage (`4.1 µA` simulated `nom_tt` leakage; all 6 analog blocks clamped to `0 V`).
  - Active (`ena = 1`, `adc_en = 0`, `needle_en = 0`): `~1–2 mA` average (`8 MHz` divider + `32 kHz` synth + 1× R-2R ladder DC current `<= 160 µA`).
  - Full active (`ena = 1`, `adc_en = 1`, `needle_en = 1`, all 5 ADCs ramping at `320 kHz`): `~3–6 mA` average DC (`< 30 mW`), with brief nanosecond switching current spikes during synchronous `clkbuf_20` ramp transitions (`~150–190 mA` peak instantaneous into local capacitance).
  - Recommended bench supply current limit: **`25 mA`** during initial bring-up (raise to `50 mA` only if shared with external board buffers).
- **PCB Decoupling**:
  - Place **`100 nF` X7R (`0402`/`0603`) + `10 nF` C0G/NP0** ceramic capacitors within `< 3 mm` of the `VDD`/`VSS` package pins, backed by a **`10 µF`** bulk capacitor (`93.90 pF` of on-chip `fillcap` decap handles sub-nanosecond transients inside the macro).
- **CRITICAL — ESD & Power-Sequencing Rule (`V3-BRINGUP-P1-1`)**:
  - **NEVER apply voltage `> VDD + 0.3 V` to `ua[5:0]` or any digital input pin while `VDD = 0 V` (unpowered) or ramping up.**
  - Forward-biasing the upper ESD clamp diode on `asig_5p0`, `in_c`, or `in_s` back-powers the `VDD` rail through the pad clamp and risks latch-up or metallization damage.
  - **Required fixture practice**: Power all external CV op-amp buffers and digital level drivers from the **same `VDD` supply** (or enable them strictly *after* `VDD` reaches `5.00 V`), and place `1 kΩ` current-limiting series protection ahead of external Eurorack CV jacks (with external BAT54S Schottky clamps to `VDD`/`VSS` on the PCB).

---

## 4. Mandatory Power-On Reset Pulse (`V1-B1`)

- **Hardware Fact**: Of the `227` sequential cells in `MegaBytebeatChipathon`, **`223` are synchronous-reset-only flip-flops** (`216× dffq_1 + 7× dffq_2`) and only `4` are asynchronous-reset flip-flops (`dffrnq_1` for `rst_n_s0/s1` and `ena_s0/s1`). There is **no internal Power-On Reset (POR)** circuit.
- **Failure Mode if Skipped**: Powering up with static `rst_n = 1` leaves `base_track`, `grain_sel`, `ClkDiv250`, and `AdcRamp8b` in arbitrary power-on states (`~97%` probability of non-Track-0 boot or stale phase).
- **Mandatory Bring-Up Sequence**:
  1. Hold `rst_n = 0` and `ena = 0` during `VDD` ramp-up to `5.00 V`.
  2. Start the **`8.000 MHz` `clk`** (clean `0–5 V` CMOS square wave).
  3. Keep `rst_n = 0` for **`>= 2 clk` cycles (`>= 250 ns`; recommend `>= 10 µs` via MCU or RC supervisor)** while `8.000 MHz clk` is actively toggling — internally `clk_en = tick_en | (~rst_n_s1) | ...` forces both `u_icg` and `u_icg_adc` open during reset so all `223` synchronous-reset FFs on `clk`, `gclk_adc`, and `gclk` deterministically clear to their reset state (`base_track = 0`, `grain_sel = 3`, `t = 0`, `pcm = 0`).
  4. Deassert `rst_n = 1` cleanly, then assert `ena = 1` to begin synthesis.
  5. Note: When `ena` later drops `1 → 0`, the internal `ena_q & ~ena_s1` flush register delivers 1 final `gclk`/`gclk_adc` pulse to cleanly clamp `pcm` and all 5 ADC outputs to `0 V` before gating clocks off.

---

## 5. Mandatory External Op-Amp Buffers (`ANA-P1-9` / `V3-SIL-P2-3`)

### 5.1 Audio DAC Output `ua[5]` — Mandatory High-Z Unity-Gain Buffer
- **Impedance & Electromigration Constraint**:
  - `r2r_ladder_8bit` is a passive `ppolyf_u_1k_6p0` ladder with Thevenin output impedance **`R_out ≈ 20.8 kΩ`**.
  - At the macro layout level, `ua[5]` exits through a **single `Via1`** with a continuous DC electromigration (EM) limit of **`180 µA`**.
  - Driving a standard unbuffered `10 kΩ` audio line input directly from `ua[5]` both attenuates signal amplitude by `67%` **and** draws `~160–240 µA` at full scale (risking DC EM violation if shorted or loaded `< 10 kΩ`).
- **Required Circuit**:
  - Connect `ua[5]` directly (short trace, `< 20 pF` parasitic) to the non-inverting (`+`) input of a **rail-to-rail CMOS unity-gain op-amp buffer** powered from `5.00 V VDD` (e.g., **MCP6002**, **OPA2350**, or **TLV2372**, input bias `< 1 nA`, `R_in > 10^12 Ω`).
  - Follow the buffer output with a `10 µF` AC-coupling capacitor + optional 1st/2nd-order `3.5 kHz` reconstruction LPF (or `100 Ω` output series resistor) before feeding headphones/line-in/scope/ADC.
  - Even for a DMM static linearity test, use a `>= 10 MΩ` bench DMM (draws `< 0.5 µA`, >300× below the `180 µA` Via1 EM limit) or measure after the unity-gain buffer.

### 5.2 Ramp ADC Analog Inputs `ua[4:0]` — Low-Impedance Source Requirement
- **Kickback & Summing Current Physics**:
  - Each `sc_adc_ramp_1ch_8b` sums the external CV `ua[i]` against its internal 8-bit R-2R ramp through a `20 kΩ` poly resistor (`R_in ≈ 40 kΩ` effective to the ramp node). As the internal ramp steps at `320 kHz`, up to `±125 µA` of dynamic current flows into/out of `ua[i]`.
  - Any source impedance `R_src` causes a voltage droop / scale error `ΔV ≈ I_sum × R_src`. To keep linearity error `< 0.5 LSB` (`< 9.8 mV` at 5 V):
    - **Active CV / 1V/Oct sources (`ua[4:0]`)**: Drive through a **`<= 100 Ω` output-impedance rail-to-rail op-amp buffer** (e.g., MCP6004 / OPA4350) powered from `VDD`.
    - **Manual bench trimpots (static DC CV)**: Use a **`1 kΩ` potentiometer bypassed directly at the pin with `10 µF` (low-ESR ceramic/electrolytic) + `100 nF`** to absorb the `320 kHz` ramp ripple (`< 0.1 mV` ripple). Never drive `ua[4:0]` directly from an unbypassed `10 kΩ–100 kΩ` potentiometer.

---

## 6. Comparator `V_M` Calibration Procedure (`ANA-P1-8`)

- **Physical Behavior**:
  - The ramp ADC comparator is a 3-stage CMOS inverter chain (`aoi21_1 → inv_1 → buf_2`) whose switching threshold `V_M` is **`2.416 V` typical at `VDD = 5.00 V, 25 °C`** (an inherent **`-150 mV` systematic offset** below ideal `VDD / 2 = 2.500 V`, corresponding to `~+7–8` LSB code shift).
  - Across process skew (`sf` / `fs` corners), `V_M` shifts by up to **`±570 mV`** (shifting the active `0..255` ramp window linearly in voltage while remaining 100% monotonic with `max |INL| <= 0.31 LSB`).
  - Temperature drift is mild: `~35 mV` across full `-40..125 °C` industrial range (`< 15 mV` across indoor `15–45 °C` bench operation).
- **2-Point Bench Calibration Procedure (per die)**:
  1. Select **Track 22 (`DmmRamp`)** or enable **`needle_en = 1`** with `base_track = 0` (`adc_en = 0`) and observe `ua[5]` on an oscilloscope/audio capture.
  2. Drive `ua[4]` from a precision `0–5.000 V` buffered DAC/bench source (`1 mV` resolution).
  3. **Find `V_low` (Track `0 → 1` boundary, semitone 0.5, ideal code `2.13`)**: Sweep `ua[4]` upward from `0.000 V` in `2 mV` steps until the waveform on `ua[5]` switches from Track `0` (`The42Melody`) to Track `1` (`FractalTrees`). Record `V_01`.
  4. **Find `V_high` (Track `23 → 0` wrap, semitone 23.5, ideal code `100.27`, or `2.000 V` octave C2)**: Continue sweeping upward and record `V_12` (Track `11 → 12`, +1.000 V nominal) and `V_24` (Track `23 → 0`, +2.000 V nominal).
  5. **Compute Per-Die Calibration**:
     - Measured gain slope: `S = (V_24 - V_01) / 23.0` (`~83.33 mV/semitone` nominal, `1.000 V/oct`).
     - Measured `V_M` offset: `V_offset = V_01 - 0.5 × S` (typically `~-0.15 V` to `+0.15 V` at `tt`, up to `±0.57 V` at `sf`/`fs`).
     - Apply `V_cal(target_V) = target_V + V_offset` (or scale/offset trimmer on the 1V/Oct Eurorack input buffer) so every semitone lands dead-center in its `±41.7 mV` window.
  6. For `ua[3:0]` CV inputs, verify the same `V_offset` by selecting **Track 22 (`DmmRamp`: `(t >> a) as u8`)** with `adc_en = 1`: sweeping `ua[0]` across `0–5 V` steps the top nibble `a = code[7:4]` through `0..15`, halving the sawtooth frequency at each `~312.5 mV` threshold (`31.25 Hz`, `15.625 Hz`, `7.8125 Hz`, ...).

---

## 7. Bench Equipment, Test Fixture & Step-by-Step Verification Matrix

### 7.1 Required Bench Equipment
- Regulated dual/single low-noise DC power supply (`5.00 V ± 1%`, `25 mA` current limit, ammeter readout `10 µA` resolution)
- Function generator or MCU clock source (`8.000 MHz`, `0–5 V` CMOS square wave, `< 10 ns` rise/fall)
- Microcontroller / pattern generator (`5 V` CMOS logic, e.g., RP2040/STM32 + `74HCT` level shifter or Arduino Mega/Uno) to drive the 11 digital control inputs (`rst_n`, `ena`, `adc_en`, `needle_en`, `track_up/down`, `step_in`, `step_mode`, `t_reset`, `grain_up/down`)
- 2-channel+ oscilloscope (`>= 100 MHz` bandwidth, FFT math) + 24-bit USB audio interface (for `8 kHz` WAV capture & THD/SNR FFT)
- `>= 5.5`-digit bench DMM (`>= 10 MΩ` input impedance) for 256-code DAC static DNL/INL measurement
- Precision `0–5.000 V` voltage source (or 12–16-bit bench DAC) driving buffered `ua[4:0]`
- Custom carrier PCB with: `100 nF + 10 nF + 10 µF` decoupling at `VDD`/`VSS`, rail-to-rail unity-gain buffer (`MCP6002`/`OPA2350`) on `ua[5]`, 5× rail-to-rail buffers (`<= 100 Ω`) on `ua[4:0]` powered from `VDD`, and `1 kΩ` + Schottky clamp protection on external jacks

### 7.2 Step-by-Step Bring-Up & Functional Verification Matrix

| Step | Test Case | Setup / Stimulus | Expected Observation | Pass Criterion |
|---:|---|---|---|---|
| **T0** | Unpowered ESD & Continuity | `VDD = 0 V`; DMM diode-check `VDD↔VSS` and each pad to `VDD`/`VSS` | No dead short (`R > 10 kΩ`); clean ESD diode forward drop `~0.5–0.7 V` | Zero shorts; all 20 pads show intact ESD diodes |
| **T1** | Power-Up & Standby Clamping | Ramp `VDD → 5.00 V` (`25 mA` limit) with `rst_n = 0, ena = 0`, `clk` off then `8.000 MHz`; verify floating `rst_n` stays LOW via `rst_n_PD=1` | `I_DD < 50 µA` (typ `< 10 µA`); buffered `ua[5] = 0.000 V ± 5 mV`; all 5 ADC nodes clamped | Zero crowbar; `ua[5] < 10 mV`; standby current within budget |
| **T2** | Mandatory POR & Divider Rate | `8.000 MHz clk` running; hold `rst_n = 0` for `>= 10 µs`, raise `rst_n = 1`, raise `ena = 1` (`adc_en=0, needle_en=0, step_mode=0`) | Immediate Track `0` (`The42Melody`) waveform on `ua[5]` with `125.00 µs` (`8.000 kHz`) zero-order-hold steps; confirm `ena 1→0` clamps `ua[5] → 0 V` within `1` sample | Exact `8.000 kHz ± 0.1%` DAC update rate; Track 0 bit-exact vs reference WAV; clean standby clamp |
| **T3a** | DAC Sawtooth & AC Audio (Track 22) | Pulse `track_down` twice (`0→23→22` = `DmmRamp`, `adc_en=0` → `a=0`) | Clean 256-step sawtooth ramp on `ua[5]` from `0 V` to `~4.98 V` at exact **`31.250 Hz`** (`8000 / 256 Hz`) | Exact `31.25 Hz` period, zero missing/inverted major-carry (`127→128`) glitches, smooth monotonic ramp |
| **T3b** | DAC 256-Code Static DNL/INL (Track 23) | Pulse `track_up` once (`22→23` = `DmmStaircase`); assert `step_mode = 1`, pulse `t_reset` (`t=0`), confirm default `grain_sel=3` (`256`); step `step_in` `0..255` times and log DMM voltage at each code `k` | `ua[5]` holds steady DC code `k` (`k × VDD / 256`), advancing `+1 LSB` (`~19.53 mV`) per `step_in` pulse | **100% monotonic** (`DNL > -1.0 LSB`), `max |DNL| < 1.0 LSB`, `max |INL| < 1.5 LSB`, `V(255) - V(0) >= 4.90 V` |
| **T4** | Exhaustive 24-Track Stepping | `step_mode = 0, adc_en = 0, needle_en = 0`; pulse `track_up` (`>= 100 µs` pulse width, `> 3 gclk` cycles) 24 times; verify `23→0` wrap, `track_down` `0→23` wrap, and `track_up & track_down = 1` reset to Track `0` | Capture `>= 2 s` of `8 kHz` audio per track (`0..23`) and cross-correlate against RTL reference waveforms | **24/24 tracks** match canonical reference (`r > 0.99`), clean mod-24 wrap & simultaneous-high reset |
| **T5** | Variable Grain-Size & Transport | Select Track `22` (`DmmRamp`); assert `step_mode = 1`; test `grain_down` ×3 (`sel=0`, `64` samples = `8.0 ms` loop) through `grain_up` ×7 (`sel=7`, `1792` samples = `224 ms` loop), verify saturation at `0`/`7`, simultaneous `grain_up & grain_down` reset to `3` (`256`), `step_in` advancing window, and `t_reset` snapping to `0` | Loop duration on oscilloscope matches exact `{8, 12, 24, 32, 48, 96, 160, 224} ms` across `grain_sel = 0..7`; `step_in` shifts ramp phase by exact grain length | All 8 grain durations exact to `±1` sample (`±125 µs`); saturation, reset, and `t_reset` verified |
| **T6** | 8-Bit CV Ramp ADCs (`ua[3:0]`) | Perform §6 `V_M` calibration; set `adc_en = 1`; on Track `22`, sweep `ua[0]` `0–5 V` (confirm 16 frequency octaves `a=0..15`); on Track `0` (`The42Melody`) & Track `8` (`RrrolaCa98`), sweep `ua[0..3]` across `0–5 V` and verify dynamic modulation & `1.250 kHz` response | Smooth monotonic parameter modulation across all 4 CV channels; zero crosstalk onto `ua[5]` exceeding `-50 dBc` | All 4 CV ADCs monotonic across active calibrated window; ADC-to-DAC bleed `< 1 LSB` |
| **T7** | 1V/Oct Track Needle (`ua[4]`) | Set `needle_en = 1, adc_en = 0, base_track = 0`; sweep calibrated `ua[4]` across `C0..B1` (`0..1.917 V + V_offset`, `83.33 mV/semitone`) and upper octaves (`2.0–5.0 V`); repeat with `base_track = 5` | Every semitone selects exact track `n` (`0..23`); `2.000 V` wraps cleanly back to Track `0`; `base_track = 5` transposes cleanly to `(5 + n) mod 24` | All 24 semitone bins hit cleanly within `±20 mV` of calibrated centers; mod-24 wrap & transpose exact |

### 7.3 Reference 24-Track Anthology Index

Each track has an 8-second `8.000 kHz` 8-bit PCM reference WAV under [`docs/wav/`](wav/) for bring-up audio correlation (`T2`, `T4`):

| Track | Name | Reference WAV | Canonical Formula (Default Parameters, `adc_en = 0`) |
|---:|---|---|---|
| `0` | The 42 Melody | [`track_00_the42melody.wav`](wav/track_00_the42melody.wav) | `t * (42 & t >> 10)` |
| `1` | Fractal Trees | [`track_01_fractaltrees.wav`](wav/track_01_fractaltrees.wav) | `t \| t % 255 \| t % 257` |
| `2` | Untitled (droid) | [`track_02_untitleddroid.wav`](wav/track_02_untitleddroid.wav) | `(t >> 6 & 1) ? (t >> 5) : (-t >> 4)` |
| `3` | A Tune to Share | [`track_03_atunetoshare.wav`](wav/track_03_atunetoshare.wav) | `t * (t >> 9 \| t >> 13) & 16` |
| `4` | Sierpinski Harmony | [`track_04_sierpinskiharmony.wav`](wav/track_04_sierpinskiharmony.wav) | `(t * 5 & t >> 7) \| (t * 3 & t >> 10)` |
| `5` | Algorithmic Symphony #1 | [`track_05_viznut_orig.wav`](wav/track_05_viznut_orig.wav) | `t * (((t >> 12) \| (t >> 8)) & (63 & (t >> 4)))` |
| `6` | Lost in Space | [`track_06_lost_in_space.wav`](wav/track_06_lost_in_space.wav) | `((t * (t >> 8 \| t >> 9) & 46 & t >> 8)) ^ (t & t >> 13 \| t >> 6)` |
| `7` | Melody Construction | [`track_07_viznut_melody.wav`](wav/track_07_viznut_melody.wav) | `(t * ((3 + (1 ^ t >> 10 & 5)) * (5 + (3 & t >> 14)))) >> (t >> 8 & 3)` |
| `8` | CA98 Packed-Hex Sequencer | [`track_08_rrrola_ca98.wav`](wav/track_08_rrrola_ca98.wav) | `t * (0xCA98CA98 >> (t >> 9 & 30) & 15) \| t >> 8` |
| `9` | Street Surfer | [`track_09_street_surfer.wav`](wav/track_09_street_surfer.wav) | `(t & 4096) ? ((t * (t ^ t % 255) \| (t >> 4)) >> 1) : (t >> 3) \| ((t & 8192) ? t << 2 : t)` |
| `10` | xpansive + varjohukka | [`track_10_viznut_xpansive_varjo.wav`](wav/track_10_viznut_xpansive_varjo.wav) | `(t >> 7 \| t \| t >> 6) * 10 + 4 * (t & t >> 13 \| t >> 6)` |
| `11` | Stimmer's Melody | [`track_11_stimmer_melody.wav`](wav/track_11_stimmer_melody.wav) | `(t * (4 \| 7 & t >> 13) >> ((~t >> 11) & 1) & 128) + (t * (t >> 11 & t >> 13) * ((~t >> 9) & 3) & 127)` |
| `12` | Crowd | [`track_12_crowd.wav`](wav/track_12_crowd.wav) | `((t << 1) ^ ((t << 1) + (t >> 7) & t >> 12)) \| t >> (4 - (1 ^ 7 & (t >> 19))) \| t >> 7` |
| `13` | Neurofunk | [`track_13_neurofunk.wav`](wav/track_13_neurofunk.wav) | `t * ((t & 4096 ? t % 65536 < 59392 ? 7 : t & 7 : 16) + (1 & t >> 14)) >> (3 & -t >> (t & 2048 ? 2 : 10)) \| t >> (t & 16384 ? t & 4096 ? 10 : 3 : 2)` |
| `14` | Aliens Encounter + Drums | [`track_14_aliens_encounter_drums.wav`](wav/track_14_aliens_encounter_drums.wav) | `t * (t & 16384 ? 6 : 5) * (4 - (1 & t >> 8)) >> (3 & t >> (t & 4096 ? 2 : 9)) \| t >> (t & 4096 ? 3 : 4)` |
| `15` | Child Swings | [`track_15_child_swings.wav`](wav/track_15_child_swings.wav) | `t >> 9 & 2 * t & 10 * t \| t >> 5 & 6 * t` |
| `16` | Sierpinski Drums | [`track_16_stephth_drums.wav`](wav/track_16_stephth_drums.wav) | `(t * 9 & t >> 4 \| t * 5 & t >> 7 \| t * 3 & t / 1024) - 1` |
| `17` | Tejeez 123 | [`track_17_tejeez_123.wav`](wav/track_17_tejeez_123.wav) | `t * (((t >> 11) & (t >> 8)) & (123 & (t >> 3)))` |
| `18` | The 8-Bit Echo | [`track_18_eight_bit_echo.wav`](wav/track_18_eight_bit_echo.wav) | `(t - (t >> 4 & t >> 8) & t >> 12) - 1` |
| `19` | Hard Level | [`track_19_hard_level.wav`](wav/track_19_hard_level.wav) | `t * (t & 16384 ? 7 : 5) * (5 - (3 & t >> 8)) >> (3 & -t >> (t & 4096 ? 2 : 16)) \| t >> (t & 16384 ? t & 4096 ? 3 : 4 : 3)` |
| `20` | 1st Video #2 | [`track_20_tejeez_1st.wav`](wav/track_20_tejeez_1st.wav) | `(t * (t >> 5 \| t >> 8)) >> (t >> 16)` |
| `21` | 1st Video #3 | [`track_21_visy_1st.wav`](wav/track_21_visy_1st.wav) | `t * ((t >> 9 \| t >> 13) & 25 & t >> 6)` |
| `22` | **DMM / Scope Ramp (BIST)** | [`track_22_dmm_ramp.wav`](wav/track_22_dmm_ramp.wav) | `(t >> a) & 0xFF` (`a = 0` → `31.25 Hz` full-scale 0..255 sawtooth) |
| `23` | **DMM DC Staircase (BIST)** | [`track_23_dmm_staircase.wav`](wav/track_23_dmm_staircase.wav) | `(t >> 8) & 0xFF` (`step_mode = 1, grain_sel = 3` → static DC code, `+1 LSB` per `step_in`) |

### 7.4 Summary Pass / Fail Criteria

A fabricated die passes silicon bring-up if and only if **all** of the following hold at `VDD = 5.00 V ± 1%`, `25 °C`:
1. **Power & Standby**: No power/ESD shorts; `I_DD(standby) < 50 µA`; `ua[5](ena=0) < 10 mV`.
2. **Clock & Reset**: Post-POR (`rst_n` LOW `>= 10 µs` with `8.000 MHz clk`) cleanly boots to Track `0` at `8.000 kHz ± 0.1%` DAC sample rate.
3. **DAC Linearity (Track 23)**: All 256 codes monotonic (`DNL > -1.0 LSB`), `max |DNL| < 1.0 LSB`, `max |INL| < 1.5 LSB`, full-scale swing `>= 4.90 V` into `>= 10 MΩ` buffer.
4. **Digital Functionality**: All 24 tracks verified bit-exact (`r > 0.99`), mod-24 track stepping/reset, all 8 grain sizes (`64..1792`), `step_mode`/`step_in`/`t_reset` verified.
5. **Mixed-Signal ADCs (5 Channels)**: After 2-point `V_M` calibration, all 4 CV channels (`ua[3:0]`) modulate monotonically and `ua[4]` hits all 24 1V/Oct Track Needle bins (`0..23`) with clean mod-24 octave wrap and transpose.
