# MegaBytebeatChipathon

IEEE SSCS Open-Source Chipathon 2026 submission by **xls-team** (Discord: `proppy`).

**`MegaBytebeatChipathon`** is a 5.0 V GF180MCU (`gf180mcuD`, `gf180mcu_fd_sc_mcu7t5v0`) mixed-signal 24-track algorithmic bytebeat audio synthesizer macro combining:
- An `8.000 MHz` dual-tap integrated clock-gating (ICG) divider (`/25` → `320.000 kHz` ADC ramp clock; `/250` → `32.000 kHz` synthesizer clock → `/4` = `8.000 kHz` audio PCM sample rate)
- A 24-track bytebeat anthology core with digital track stepping (`track_up`/`track_down`), 1V/Oct Track Needle transpose (`ua[4]`), variable grain-size transport (`step_mode`/`step_in`/`t_reset`/`grain_up`/`grain_down`), and two built-in DMM/scope test tracks (Track 22 sawtooth ramp, Track 23 DC staircase)
- **5× self-contained 8-bit resistive-summing ramp ADCs** (`sc_adc_ramp_1ch_8b` on `ua[4:0]`, `1.250 kHz` refresh): 4× CV parameters (`ua[3:0]`) + 1× 1V/Oct Track Needle (`ua[4]`)
- **1× 8-bit poly-resistor R-2R audio DAC** (`r2r_ladder_8bit` on `ua[5]`, `20.8 kΩ` output impedance, `8.000 kHz` PCM audio)
- **24 dedicated per-pin pad-control outputs** (`<name>_PD = 1`, `<name>_PU = 0` via dedicated `tieh`/`tiel` + `buf_4` pairs) for all 12 digital input pads, guaranteeing electrically distinct pins for flattened Magic/Netgen LVS

> **Source repository**: [`proppy/ttgf-megabytebeat`](https://github.com/proppy/ttgf-megabytebeat) (DSLX/XLS RTL, analog macro generators, LibreLane PnR configuration, cocotb RTL/GL/SDF/AMS-SPICE verification, and Kepler Formal LEC/SEC).  
> **Post-silicon bring-up & characterization plan**: [`docs/test_plan.md`](docs/test_plan.md).  
> **Export Control**: The signed GF Export Control form (Rev 8.2) is provided privately via email to the Chipathon integration lead and intentionally omitted from this public repository.

---

## Repository Layout

```text
chipathon26-megabytebeat/
├── .gitignore
├── README.md
├── info.yaml                               # Chipathon 2026 metadata & 20-pad pinout
├── lvs_config.json                         # extra_be_checks (wafer.space-run1) LVS config
├── docs/
│   └── test_plan.md                        # Post-silicon bring-up & characterization test plan
├── gds/
│   └── MegaBytebeatChipathon.gds           # Unfilled single-topcell hardened GDSII
├── lef/
│   └── MegaBytebeatChipathon.lef           # Hardened macro abstract LEF
├── verilog/
│   └── gl/
│       └── MegaBytebeatChipathon.pnl.v     # Powered post-PnR gate-level Verilog (.VDD/.VSS)
└── spice/
    ├── r2r_ladder_8bit.lvs.spice           # Schematic-derived XR_ LVS SPICE (8-bit R-2R DAC)
    └── sc_adc_ramp_1ch_8b.spice            # Schematic-derived XR_ LVS SPICE (8-bit ramp ADC)
```

---

## Verified Signoff Summary

All hardened views on `main` were produced by verified 100% green CI run [`49865806555`](https://github.com/proppy/ttgf-megabytebeat/actions/runs/49865806555) (`proppy/ttgf-megabytebeat`, commit `7aed0bc`, LibreLane `3.1.0rc1`, `gf180mcuD` 5.0 V):

| Signoff Metric | Verified Result | Gate / Spec |
|---|---|---|
| **Top Cell / Die Area** | `MegaBytebeatChipathon`, `896.00 × 760.48 µm` (`681,390 µm²`) | Unfilled, single topcell, `0/0` `PR_bndry` |
| **Core Area / Utilization** | `582,992 µm²`; `63.48%` total (`61.83%` stdcell) | `21,126` stdcells, `6` analog macros, `227` DFFs |
| **On-Chip Decap** | **`93.90 pF`** (`18,127` 4-track `fillcap_*` units) | `>= 75.0 pF` |
| **9-Corner Post-PnR STA** | **0** Setup / **0** Hold / **0** Max-Cap / **0** Max-Slew / **0** Max-Fanout | All 9 `min/nom/max × ss/tt/ff` corners clean |
| **Worst Setup / Hold Slack** | Setup WS **`+75.7848 ns`** (`max_ss_125C_4v50`); Hold WS **`+0.3562 ns`** (`min_ff_n40C_5v50`) | `>= 0 ns` across all 9 corners |
| **Calibrated Static IR Drop** | `VDD`: **`18.49 mV`** worst (`2.83 mV` avg); `VSS`: **`17.98 mV`** worst (`3.06 mV` avg) | `nom_ss_125C_4v50` (`40,527` nodes), `0` grid violations |
| **DRC (Magic + KLayout)** | **0** Magic DRC, **0** KLayout DRC (`gf180mcu.drc` `decks=all,-cup,-density,-dummy`), **0** Illegal Overlaps | 0 errors |
| **LVS & XOR** | **0** LVS errors (`Circuits match uniquely.` — LibreLane + zero-blackbox flattened Netgen LVS), **0** XOR diffs | 0 errors |
| **Antenna** | **0** violating nets, **0** violating pins | 0 violations |
| **Formal & Post-PnR Sim** | Kepler Formal LEC + SEC equivalent; Verilator + Icarus 4-state + `max_ss`/`min_ff` SDF + `ngspice` AMS co-sim PASS | 100% PASS |

### Artifact Provenance (SHA-256)

| File | Bytes | SHA-256 |
|---|---:|---|
| `gds/MegaBytebeatChipathon.gds` | `14,920,394` | `2106d6fe0d1cbd285a7e3154c3469ffb1c2fb6eea8adbec03cd32459df1f62bf` |
| `lef/MegaBytebeatChipathon.lef` | `16,551` | `bb71c2f65f9922dc3e8e06440020eb7ecdf9dc3c0f76a9fd47c0a9819ed3df2c` |
| `verilog/gl/MegaBytebeatChipathon.pnl.v` | `5,379,544` | `5ee52a2a7379b9366f43ab145f27841ba1ab54b2558047184bccbb2d0def35d5` |
| `spice/r2r_ladder_8bit.lvs.spice` | `2,046` | `4c936e5b0096a158689c16cda3f8641aa58a6db039aa76dbcadf14a63a3b40b7` |
| `spice/sc_adc_ramp_1ch_8b.spice` | `3,870` | `ad7a35ec0b03179d622180051df5afe7baab02c1f4312d2998d9756ad0f2ec00` |

---

## Integration Readiness (Phase 1 → Phase 2)

- **Phase 1 (Current `main` Package)**:
  - `MegaBytebeatChipathon` (`896.00 × 760.48 µm`, 20 pads in 1 power/ground group) is classified as **Mixed-Signal** and automatically fits **Block `A`** (`1110 × 1110 µm`, 22 slots `W12–W22, N01–N11`), leaving 2 trailing unused slots (`N10–N11`).
  - All 44 top-level pins (`VDD`, `VSS`, `ua[0..5]`, 12 digital inputs, and 24 `<name>_PD`/`<name>_PU` outputs) match `info.yaml` with `unmatched = 0`.
  - **South Analog Pin Routing Note**: `ua[5:0]` are exposed on the South edge on **`Metal2`** (`0.56 µm` width, `y = 0.000..0.560 µm` at `x = 75.04, 224.00, 372.96, 521.92, 670.88, 819.84 µm`). Any wider top-level analog strap connecting to `ua[5:0]` must taper cleanly to `0.56 µm` `Metal2` at the macro boundary.
  - **Power & Digital Pin Layers**: `VDD` / `VSS` expose `Metal4` + `Metal5` ring/stripe pins (`PDN_ENABLE_PINS: true`); all 12 digital inputs and 24 `<name>_PD`/`<name>_PU` outputs sit grouped on the North edge (`Metal2`, `0.56 µm`, `y = 759.920..760.480 µm`).
- **Phase 2 (Padframe DEF Abutment)**:
  - As soon as a Block `A` slot is assigned and `<TEAM>_A.def` (`1110 × 1110 µm`) is generated, `proppy/ttgf-megabytebeat`'s `chipathon/` flow is ready to re-harden directly against `FP_DEF_TEMPLATE: <TEAM>_A.def` (`FP_TEMPLATE_COPY_POWER_PINS: true`, `PDN_ENABLE_PINS: false`) and update `main` with the abutted GDS/LEF/PNL views.
