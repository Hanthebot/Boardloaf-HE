# Analog Hall Effect Features — Implementation Guide

## Overview

Extends Boardloaf-HE's Hall Effect sensing beyond binary key press detection (APC/Rapid Trigger) into proportional/analog features driven by per-key press depth. Built incrementally from a common base, each feature in its own branch.

## Branch Structure

```
main ── feature/analog-base ── feature/analog-mousekey (this branch)
                              ├── feature/multi-stage    (planned)
                              └── feature/analog-repeat  (planned)
```

---

## Base Infrastructure (`feature/analog-base`)

### Press Depth Table

**File:** `he_switch_matrix.c:39` / `he_switch_matrix.h:65`

```c
extern uint16_t he_depth[HE_MATRIX_ROWS][MATRIX_COLS];
```

Computed once per `he_matrix_scan()` cycle, right after the raw ADC read:

```c
range = noise_ceiling[r][c] - bottoming_reading[r][c]
depth = ((noise_ceiling - sw_value) * 1000) / range  // 0 (resting) … 1000 (bottomed)
```

- 0 = resting (key not touched, or at noise_ceiling)
- 1000 = fully pressed (at or past bottoming_reading)
- 0.1 % resolution per count
- Zero overhead on existing logic (`he_update_key()` uses `sw_value` directly, not `he_depth`)
- Negative temperature drift handled by the existing real-time noise floor recalibration in `he_update_key()`; depth will reflect the adjusted range next cycle

### Custom Keycodes

**File:** `analog_common.h`

| Keycode     | Bit        | Index | Function              |
|-------------|------------|-------|-----------------------|
| `AM_MS_UP`  | bit 0      | 0     | Analog cursor up      |
| `AM_MS_DOWN`| bit 1      | 1     | Analog cursor down    |
| `AM_MS_LEFT`| bit 2      | 2     | Analog cursor left    |
| `AM_MS_RIGHT`| bit 3     | 3     | Analog cursor right   |
| `AM_WH_UP`  | bit 4      | 4     | Analog scroll up      |
| `AM_WH_DOWN`| bit 5      | 5     | Analog scroll down    |
| `AM_WH_LEFT`| bit 6      | 6     | Analog scroll left    |
| `AM_WH_RIGHT`| bit 7     | 7     | Analog scroll right   |
| `AM_SNIPE`  | bit 8      | 8     | Sniper modifier       |
| `AM_MULTI`  | bit 9      | 9     | Multi-stage trigger   |

Keycodes are defined via `SAFE_RANGE` (QMK user keycode base) and are available to compiled keymaps. They are **not** discoverable by the Vial GUI keycode picker (Vial only knows the stock QMK keycode list). For Vial-only use, assign the stock mouse keycodes instead — the mousekey feature maps them onto the same internal slots:

| Stock keycode | Internal slot | Analog function |
|---------------|---------------|-----------------|
| `KC_MS_U`     | 0             | Analog cursor up |
| `KC_MS_D`     | 1             | Analog cursor down |
| `KC_MS_L`     | 2             | Analog cursor left |
| `KC_MS_R`     | 3             | Analog cursor right |
| `KC_WH_U`     | 4             | Analog scroll up |
| `KC_WH_D`     | 5             | Analog scroll down |
| `KC_WH_L`     | 6             | Analog scroll left |
| `KC_WH_R`     | 7             | Analog scroll right |
| `KC_ACL0`     | 8             | Snipe modifier (repurposed) |

The stock keycodes are intercepted in `process_record_kb()`, so QMK's normal time-based mousekey movement is replaced by depth-based analog movement. Mouse buttons (`KC_BTN1`…) still pass through unchanged, and the analog task copies the current button state from `mousekey_get_report()` so a held button is never released by an analog movement report.

### Activity Tracking

**File:** `boardloaf_he.c:72`

```c
uint16_t analog_activity_mask = 0;
```

- Each bit tracks one analog keycode's press/release state
- `process_record_kb()` in the base branch sets/clears bits inline
- Child branches move this to dedicated handlers

### Hooks

**File:** `boardloaf_he.c`

```c
bool process_record_kb(uint16_t keycode, keyrecord_t *record);
void housekeeping_task_kb(void);
```

- `process_record_kb`: delegates to `return process_record_user()` for non-analog keycodes
- `housekeeping_task_kb`: calls `housekeeping_task_user()`
- Child branches override these to inject analog processing

### VIA Reserved IDs

**File:** `via_he.c` (both dev and vial)

| ID  | Name (base enum)       | Handlers added by  |
|-----|------------------------|--------------------|
| 17  | `id_analog_mouse_enable`| — (reserved)       |
| 18  | `id_analog_mouse_curve` | legacy, not handled |
| 19  | `id_analog_mouse_deadzone`| legacy, not handled |
| 20  | `id_analog_mouse_max_speed`| analog-mousekey |
| 21  | `id_an_snipe_divisor`   | analog-mousekey    |
| 22  | `id_an_scroll_enable`   | — (reserved)       |
| 23  | `id_an_repeat_enable`   | analog-repeat      |
| 24  | `id_an_multistage_key`  | multi-stage        |
| 25  | `id_am_scroll_max`      | analog-mousekey    |
| 26  | `id_am_interval_ms`     | analog-mousekey    |
| 27  | `id_am_mouse_config`    | analog-mousekey (aggregate runtime) |
| 28  | `id_am_mouse_config_save`| analog-mousekey (aggregate + save) |

---

## Analog Mousekey (`feature/analog-mousekey`)

### Architecture

```
process_record_kb()         ──► analog_mousekey_process_record()
                                     │
                              maps stock KC_MS_*/KC_WH_*/KC_ACL0 and
                              optional AM_* keycodes to internal slots
                              stores row/col per slot
                              sets bit in analog_activity_mask

housekeeping_task_kb()      ──► analog_mousekey_task()
                                     │
                              1. rate-limit check (default 10 ms)
                              2. for each active cursor bit:
                                   row = analog_key_row[idx]
                                   col = analog_key_col[idx]
                                   depth = he_depth[row][col]
                                   fraction = compute_speed_fraction(depth, curve, deadzone)
                                   speed = fraction * max_speed / 1000
                                   accumulate into dx/dy
                              3. same for scroll bits → dv/dh
                              4. apply snipe divisor if AM_SNIPE active
                              5. clamp to int8
                              6. host_mouse_send(&report)
```

### Press Curve

`press_coeff_q8()` uses a piecewise anchor table to keep shallow, regular, and deep presses distinct without a large jump between them. The X anchors are fixed at 0/20/50/80/100% travel; the Y values default to:

| Depth | Press coefficient |
|---:|---:|
| 0% | 3% |
| 20% | 8% |
| 50% | 20% |
| 80% | 50% |
| 100% | 100% |

Values between anchors are linearly interpolated. This raises shallow presses above the old 2% floor while keeping the regular range slower than the old quadratic curve. All five Y values are stored in EEPROM and can be edited live from the webapp (`an_press_pct0..4`).

There is no deadzone in the analog mouse path.

### Speed Mapping

The analog speed is a product of two coefficients, not an additive offset:

```text
c_press = piecewise_press_curve(depth)   // 3% .. 100%
c_time  = C_start + (C_max - C_start) * (min(t, T) / T)^2
speed   = QMK_base * c_press * c_time * (report_interval / MOUSEKEY_INTERVAL)
```

- `QMK_base = QS_mousekey_move_delta * mk_max_speed` (QMK's max per-event unit)
- `C_start = an_time_start_pct` (default 50%)
- `C_max = an_time_max_pct` (default 115%)
- `T = min(mk_time_to_max * mk_interval, an_time_ramp_10ms * 10)` (default 800 ms; 0 = flat)
- `t` = time since the key was pressed

`c_press` is a multiplier from the anchor table. `c_time` is also a multiplier: it starts at `C_start` and ramps to `C_max` using `an_time_exp` (default exponent 2). All four time-ramp parameters are editable from the webapp.

Snipe sets `c_time = 1.0` and then divides movement, keeping precision mode slow and predictable.

The analog max-speed fields are relative multipliers with their historical defaults:

- `an_max_speed = 10` → 1× QMK cursor base
- `an_scroll_max = 5` → 1× QMK wheel base

`an_interval_ms` changes report rate, not units/second: the report interval is part of the equation, and a Q8.8 residual accumulator preserves fractional movement. So 1 ms reports (1000 Hz) have the same speed feel as 10 ms or 20 ms reports.

### First-Report Latency

QMK sends the first mouse report immediately on key press. The analog task is rate-limited by `an_interval_ms`, so a naive implementation would wait up to one interval before the first movement. A force-update flag makes the first report happen on the next `housekeeping_task_kb()` call after the press, without waiting for the interval. That keeps first-movement latency close to QMK's.

### Key Position Tracking

**File:** `he_analog_mousekey.c`

```c
uint8_t analog_key_row[10];
uint8_t analog_key_col[10];
```

When an analog keycode is pressed, `analog_mousekey_process_record()` captures the key's matrix position (row, col). The task reads `he_depth[row][col]` for the local half. The local row index depends on which half is master: left-master uses global rows 0–2, right-master uses global rows 3–5 and subtracts `HE_MATRIX_ROWS`. Keys on the **remote half** are not tracked by the analog layer; they fall through to QMK's native mousekey handling instead of being treated as a fake full press.

### Sniper Key

`AM_SNIPE` acts as a modifier: when held, all cursor movement is divided by `an_snipe_divisor` (default 10). Works for both local and remote half keys.

Because `AM_SNIPE` is not available in Vial's keycode picker, `KC_ACL0` (the stock "mouse acceleration 0" keycode) is repurposed as the snipe key. Since analog movement replaces QMK's acceleration-based movement anyway, this costs nothing and gives Vial users a snipe key without any custom keycode or webapp configuration.

`KC_ACL0` still passes through to QMK, so it also slows remote-half keys that use QMK's native mousekey handling. Snipe keeps a minimum of one movement unit per report in each active direction, so a fully pressed local key does not become completely stationary when divided by the snipe divisor.

### EEPROM Config

**File:** `he_switch_matrix.h` (extended)

Analog fields in `eeprom_he_config_t` (14 bytes total):

| Field                 | Bytes | Default | Range |
|-----------------------|-------|---------|-------|
| `an_press_pct0`       | 1     | 3       | 0–100 |
| `an_press_pct1`       | 1     | 8       | 0–100 |
| `an_max_speed`        | 1     | 10      | 1–127 |
| `an_snipe_divisor`    | 1     | 10      | 1–100 |
| `an_scroll_max`       | 1     | 5       | 1–127 |
| `an_interval_ms`      | 1     | 10      | 1–100 |
| `an_eeprom_version`   | 1     | 0xA8    | —     |
| `an_press_pct2`       | 1     | 20      | 0–100 |
| `an_press_pct3`       | 1     | 50      | 0–100 |
| `an_press_pct4`       | 1     | 100     | 0–100 |
| `an_time_start_pct`   | 1     | 50      | 0–200 |
| `an_time_max_pct`     | 1     | 115     | 0–200 |
| `an_time_exp`         | 1     | 2       | 1–4   |
| `an_time_ramp_10ms`   | 1     | 80      | 0–255 (0 = flat) |

Total EEPROM: **231 bytes** (unchanged from the previous analog layout). The analog block stays exactly 14 bytes at the same offset, so per-key HE calibration, bottoming readings, and Vial keymaps are not invalidated when upgrading.

`an_eeprom_version` keeps the same EEPROM offset as the old `an_reserved[0]`. On boot, if the byte does not match, the curve/time fields are initialized and the version is written back. Speed values are preserved when migrating from `0xA5`/`0xA6`/`0xA7`.

**Version bump rule**

Bump `AM_EEPROM_VERSION` only when the **meaning or scale** of a stored field changes. Do not bump for code-only changes, documentation changes, or default-only changes. For default-only changes, use a targeted migration:

- preserve custom values,
- replace a field only when it still equals the old default,
- bump the version afterward so the migration runs once.

The current migration is `0xA7 → 0xA8`: the previously unused `an_deadzone_pct`/`an_curve_exponent` bytes and the 8 reserved bytes are reused for the user-tunable press curve and time ramp. Per-key calibration is untouched. Runtime counterparts in `he_config_t` are loaded from EEPROM in `keyboard_post_init_kb()` and updated live via VIA.

### VIA / Webapp Configuration

All analog mouse parameters are available through VIA raw HID:

| ID | Name | Payload |
|----|------|---------|
| 20 | `id_analog_mouse_max_speed` | 1 byte (legacy single-field) |
| 21 | `id_an_snipe_divisor` | 1 byte (legacy single-field) |
| 25 | `id_am_scroll_max` | 1 byte (legacy single-field) |
| 26 | `id_am_interval_ms` | 1 byte (legacy single-field) |
| 27 | `id_am_mouse_config` | 13-byte aggregate get/set (runtime only) |
| 28 | `id_am_mouse_config_save` | 13-byte aggregate set + EEPROM persist |

The 13-byte aggregate payload is:

```text
[p0, p1, p2, p3, p4, t_start, t_max, t_exp, ramp_10ms,
 max_speed, scroll_max, snipe_divisor, interval_ms]
```

IDs 18 (`id_analog_mouse_curve`) and 19 (`id_analog_mouse_deadzone`) are legacy and no longer handled. Max speed and scroll max are relative multipliers: `10` and `5` respectively mean 1× QMK's `mk_max_speed` / `mk_wheel_max_speed`.

The calibration webapp (`webapp/index.html`) has a **Mouse Speed & Curve** panel. It fetches ID 27 on connect, sends ID 27 while dragging (live runtime update), sends ID 28 when a slider is released or **Save Mouse to EEPROM** is pressed, and includes a **Reset Mouse Defaults** button. Two canvases preview the press curve and the time ramp. The firmware still ships with usable defaults, so the panel is optional.

### Build Variants

The analog feature is a compile-time switch:

```make
# analog mousekey (default)
qmk compile -kb boardloaf_he -km vial

# stock QMK mouse keys
qmk compile -kb boardloaf_he -km vial_default
```

`vial_default` is the same Vial keymap/layout, but its `rules.mk` adds:

```make
OPT_DEFS += -DANALOG_MOUSEKEY_ENABLE=0
```

With `ANALOG_MOUSEKEY_ENABLE=0`, `process_record_kb()` does not intercept `KC_MS_*`/`KC_WH_*`, so QMK's normal mousekey handling is used. The analog EEPROM fields still exist for layout compatibility, but they are not used.

### Split Keyboard Limitation

Analog depth data is computed locally on each half but not transmitted across the split serial link. Therefore:
- **Master half keys**: full analog control (depth from `he_depth`), whether the master is the left or right half
- **Remote half keys**: fall through to QMK's native mousekey handling (normal QMK acceleration), not a fake full-press analog value

Workaround: assign analog cursor/scroll keys to the half connected via USB. Either half can be master; the local-depth index is offset for a right-side master. A future enhancement could add depth values to the split transport protocol.

### File Inventory (mousekey branch)

| File                     | Lines | Role |
|--------------------------|-------|------|
| `he_analog_mousekey.c`   | 271   | Stock/AM keycode mapping, tracking, left/right depth offset, QMK speed ramp, fixed-point task loop |
| `he_analog_mousekey.h`   | 22    | API, index constants |
| `boardloaf_he.c`         | +47   | Delegate to module, analog EEPROM defaults/migration |
| `he_switch_matrix.h`     | +17   | EEPROM + runtime fields |
| `config.h`               | +7    | Defaults + new EEPROM size |
| `rules.mk`               | +1    | SRC entry |
| `via_he.c` (×2)          | +60   | VIA set/get handlers |

### Build Verification

```bash
make boardloaf_he:vial   # Links to 99K UF2, OK
```

UF2 size unchanged from base — the new code fits within existing flash budget.

---

## Multi-Stage Keys (`feature/multi-stage`)

### Design

Each physical key assigned `AM_MULTI` in VIAL acts as two keycodes: a *shallow* keycode (light press, above split threshold) and a *deep* keycode (deep press, below split threshold). State machine in `he_multistage.c`:

```
IDLE ──AM_MULTI pressed──► SHALLOW (register shallow_kc)
SHALLOW ──depth>split──► DEEP (unregister shallow_kc, register deep_kc)
DEEP ──depth<split-hyst──► SHALLOW (unregister deep_kc, register shallow_kc)
On key release → unregister whichever stage is active, return to IDLE
```

**2G (staged layers):** Zero extra code. User sets `shallow_kc = MO(3)`, `deep_kc = MO(4)` in the webapp. `register_code16` handles layer on/off automatically.

### VIA / Webapp Split

- **VIAL**: user assigns `AM_MULTI` keycode to each physical key
- **Webapp** (VIA ID 24): per-position config — `shallow_kc` (uint16), `deep_kc` (uint16), `split_pct` (uint8, 0–100), `hysteresis` (uint8, 0–50). SET immediately persists to EEPROM.

### EEPROM Layout

```c
struct PACKED {
    uint16_t shallow_kc;
    uint16_t deep_kc;
    uint8_t  split_pct;
    uint8_t  hysteresis;
} ms_config[18];   // 18 × 6 = 108 bytes, offset 217–324
```

Total EEPROM: 325 bytes (was 217).

### File Inventory

| File | Lines | Role |
|------|-------|------|
| `he_multistage.h` | 26 | API, per-key config struct |
| `he_multistage.c` | 72 | State machine, process_record hook, housekeeping task |
| `boardloaf_he.c` | +7 | Hook calls + EEPROM init/load |
| `he_switch_matrix.h` | +7 | EEPROM struct extension |
| `via_he.c` (×2) | +16 | VIA ID 24 set/get |

### Build Verification

```bash
make boardloaf_he:vial   # 325 bytes EEPROM, clean
```

---

## Dynamic Key Repeat (`feature/analog-repeat`)

### Design

Tracks ALL non-analog key presses in a circular tracking array (`ar_track[16]`). In `housekeeping_task_kb()`, for each still-held key where `he_depth[row][col]` is available (local half):

```
interval = map(depth, 0 → 200ms, 1000 → 15ms)  // linear
if timer_elapsed(last_repeat) >= interval:
    tap_code16(keycode)           // sends press+release (5ms TAP_CODE_DELAY)
    if key still physically held: // matrix_get_row check
        register_code16(keycode)  // re-hold
```

The `tap_code16` + re-register pattern produces a clean press+release+repress for the host, triggering an additional auto-repeat character. The 5ms gap is imperceptible. If the user releases the physical key during the gap, the `matrix_get_row` check prevents a stuck key.

### VIA Config

VIA ID 23 (`id_an_repeat_enable`): toggle `ar_enabled` at runtime. Default on (enabled). No EEPROM persistence (resets to enabled on boot).

### File Inventory

| File | Lines | Role |
|------|-------|------|
| `he_analog_repeat.h` | 20 | API, tracking struct |
| `he_analog_repeat.c` | 68 | Key tracking, depth→interval mapping, repeat tap |
| `boardloaf_he.c` | +2 | Track + task hooks |
| `rules.mk` | +1 | SRC entry |
| `via_he.c` (×2) | +8 | VIA ID 23 toggle |

### Build Verification

```bash
make boardloaf_he:vial   # No EEPROM change, clean
```

---

## Verification Checklist

Use this to confirm implementation quality across all branches:

### Base Branch
- [ ] `he_depth` computed every matrix scan cycle
- [ ] `he_depth` not used by `he_update_key()` — existing APC/RT unchanged
- [ ] Custom keycodes compile and are usable in compiled keymaps
- [ ] Stock mouse keycodes (`KC_MS_*`, `KC_WH_*`, `KC_ACL0`) are usable from Vial
- [ ] `process_record_kb()` returns `false` for analog keycodes, `true` for others
- [ ] `housekeeping_task_kb()` available for child branches
- [ ] VIA IDs 17–22 reserved (no-op handlers)
- [ ] UF2 compiles to same size as main

### Analog Mousekey Branch
- [ ] `AM_MS_*` keycodes tracked with row/col position
- [ ] Stock `KC_MS_*`/`KC_WH_*` keycodes map to the same slots (Vial-only use)
- [ ] `KC_ACL0` works as the Vial-assignable snipe key
- [ ] Analog keycodes are consumed, so default QMK mousekey movement is suppressed
- [ ] `analog_mousekey_task()` rate-limited via `an_interval_ms`
- [ ] Shallow / regular / deep presses are visibly distinct
- [ ] Quadratic press curve with low floor keeps shallow presses usable
- [ ] Time ramp is long-lasting and ends at a moderate multiplier
- [ ] Snipe stays slow and predictable
- [ ] Deadzone suppresses resting noise, but shallow presses above it still move
- [ ] First report after press is forced without waiting for the report interval
- [ ] Snipe divisor applied to cursor only (not scroll)
- [ ] Scroll reported via `v`/`h` axes independently
- [ ] Left-master and right-master local keys both use the correct depth row offset
- [ ] Remote half keys fall through to QMK native mousekeys, not fake full-press analog
- [ ] VIA set/get round-trips all 13 aggregate parameters (ID 27)
- [ ] ID 28 applies and persists the aggregate config to EEPROM
- [ ] Webapp Mouse panel fetches on connect, applies live, saves on release
- [ ] EEPROM datablock stays 231 bytes; per-key calibration survives migration
- [ ] EEPROM init + load handles new fields without data corruption
- [ ] No regressions in APC/Rapid Trigger key press detection

### Multi-Stage Branch
- [x] `AM_MULTI` keycode tracked with row/col position
- [x] Per-position config stored in EEPROM and loaded at boot
- [x] State machine transitions with hysteresis (5% default gap)
- [x] Shallow/deep keycodes register/unregister via register_code16
- [x] Layer MO( ) keycodes work as deep_kc (staged layers / 2G)
- [x] VIA ID 24: set/get per-position config, persisted to EEPROM

### Analog Repeat Branch
- [x] All non-analog key presses tracked in `ar_track[16]`
- [x] Depth→interval linear mapping (15–200 ms)
- [x] `tap_code16` + re-register with physical hold check prevents stuck keys
- [x] VIA ID 23: toggle on/off at runtime
