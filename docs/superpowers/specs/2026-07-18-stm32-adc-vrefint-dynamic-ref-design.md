# STM32 ADC Dynamic VREF+ via VREFINT — Design

- **Date:** 2026-07-18
- **Status:** Approved design (pre-implementation)
- **Scope:** Zephyr ADC common API extension + `adc_stm32` driver support for
  measured / runtime-configurable internal reference millivolts
- **Upstream target:** `zephyrproject-rtos/zephyr` (design captured here for
  implementation planning; changes land against Zephyr’s ADC subsystem)

## 1. Purpose & goals

STM32 ADCs convert against **VREF+/VDDA**, not against the factory bandgap.
Zephyr’s STM32 ADC driver today exposes that scale only as a static DT property
`vref-mv` (default 3300), read into `adc_driver_api.ref_internal`. Apps that need
accurate millivolt conversion must compensate in user code (e.g. via the
`st,stm32-vref` sensor).

**Goals:**

1. Measure VREF+ from VREFINT + factory `VREFINT_CAL` **inside the ADC driver**.
2. Expose the cached value through the normal ADC API so
   `adc_ref_internal()` / `adc_raw_to_millivolts_dt()` work without app-side
   compensation.
3. Allow the application (or another subsystem) to **override** the cached mV at
   runtime (external reference / calibration table).
4. Keep other vendors’ drivers unchanged unless they opt in.

**Non-goals (this design):**

- Selecting VREFINT as a hardware ADC reference mux (STM32 does not work that way).
- Coordinated dual/interleaved multi-ADC hardware modes.
- Changing how non-internal refs use channel DT `zephyr,vref-mv`.
- Removing or replacing the `st,stm32-vref` sensor in the first slice (it may
  later share logic/cache).

## 2. Background

### 2.1 Zephyr ADC API shape

Each ADC controller is a `struct device`. The driver API is:

```c
struct adc_driver_api {
	adc_api_channel_setup channel_setup;
	adc_api_read          read;
	/* optional: read_async, submit, get_decoder */
	uint16_t ref_internal;	/* mV — today: compile-time constant */
};
```

`adc_ref_internal(dev)` returns `api->ref_internal`.

`adc_raw_to_millivolts_dt()` chooses the scale as:

- `ADC_REF_INTERNAL` → `adc_ref_internal(spec->dev)`
- otherwise → `spec->vref_mv` from channel DT `zephyr,vref-mv`

There is **no** general runtime setter today (except emulator-only
`adc_emul_ref_voltage_set`).

### 2.2 Nordic vs STM32

| | Nordic SAADC | STM32 ADC |
|---|---|---|
| `ADC_REF_INTERNAL` | True on-chip bandgap (~0.6 V) as conversion reference | Naming only: conversion is vs VREF+/VDDA |
| `ref_internal` | Fixed constant | Board DT `vref-mv` assumption |
| Factory cal for rail | N/A for that constant | VREFINT channel + `VREFINT_CAL` → compute VREF+ |

### 2.3 Existing `st,stm32-vref` sensor

Sensor client of the ADC: enables VREFINT path, reads raw, computes

\[
V_{\mathrm{REF+}} = \frac{vrefint\_cal\_mv \times VREFINT\_CAL}{VREFINT\_DATA}
\]

Does **not** update `adc_ref_internal()`. This design reuses the same formula and
DT (`vref:` node) inside `adc_stm32`.

### 2.4 Multi-ADC

Zephyr models multiple controllers as separate devices (`adc1`, `adc2`, …).
Sequences never span controllers. On STM32, VREF+ is typically one shared rail;
VREFINT is often only on one ADC. The design uses a **shared rail cache** with
per-device getters/setters.

## 3. Decisions (locked)

| Topic | Choice |
|---|---|
| Refresh policy | Once at init; again when `sequence.calibrate` is set on the **VREFINT-owning** ADC |
| Common API | **Hybrid (C):** keep `ref_internal` as fallback; add optional get/set callbacks |
| Measurement logic | Inside `adc_stm32.c` (not via sensor driver calls) |
| DT for cal/channel | Reuse existing SoC `st,stm32-vref` node |
| Multi-ADC cache | **Shared SoC/rail cache**; all STM32 ADC getters return it |
| Setter scope | **Any** STM32 ADC device may set; updates shared cache (documented rail-global) |
| `calibrate` vs app set | Re-measure on VREFINT owner **overwrites** app-set value |
| Init measure failure | ADC still initializes; keep DT fallback / prior cache |

## 4. Architecture

```
Application / adc_raw_to_millivolts_dt() / sensors
        │
        ▼
adc_ref_internal(dev) / adc_ref_internal_set(dev, mv)
        │
        ▼
adc_driver_api
  ref_internal          ← DT fallback (per instance)
  ref_internal_get      ← optional
  ref_internal_set      ← optional
        │
        ▼  (STM32, feature on)
Shared rail cache  stm32_adc_vref_mv
        ▲
        │  seed / refresh
VREFINT-owning ADC: init + sequence.calibrate
  enable path → convert → formula → cache
```

Other vendors leave get/set NULL → behavior unchanged.

## 5. Common API changes

**File:** `include/zephyr/drivers/adc.h`

```c
struct adc_driver_api {
	adc_api_channel_setup channel_setup;
	adc_api_read          read;
#ifdef CONFIG_ADC_ASYNC
	adc_api_read_async    read_async;
#endif
#ifdef CONFIG_ADC_STREAM
	adc_api_submit        submit;
	adc_api_get_decoder   get_decoder;
#endif
	uint16_t ref_internal; /* mV, static fallback */
	uint16_t (*ref_internal_get)(const struct device *dev); /* optional */
	int (*ref_internal_set)(const struct device *dev, uint16_t vref_mv); /* optional */
};

static inline uint16_t adc_ref_internal(const struct device *dev)
{
	const struct adc_driver_api *api = DEVICE_API_GET(adc, dev);

	if (api->ref_internal_get != NULL) {
		return api->ref_internal_get(dev);
	}
	return api->ref_internal;
}

static inline int adc_ref_internal_set(const struct device *dev, uint16_t vref_mv)
{
	const struct adc_driver_api *api = DEVICE_API_GET(adc, dev);

	if (api->ref_internal_set == NULL) {
		return -ENOTSUP;
	}
	return api->ref_internal_set(dev, vref_mv);
}
```

**Compatibility:** Existing drivers zero-fill new pointer fields (or explicit
NULL). No change required to Nordic/etc. for this feature.

**Syscall note:** If `adc_ref_internal` remains inline userspace-readable via
existing patterns, `adc_ref_internal_set` should be a `__syscall` (or documented
supervisor-only) consistent with other mutable ADC controls. Implementation plan
must match Zephyr’s current userspace wrapping for ADC.

## 6. STM32 driver design

**Primary file:** `drivers/adc/adc_stm32.c`  
**Kconfig:** `drivers/adc/Kconfig.stm32`  
**Bindings:** no new required ADC properties; consume `st,stm32-vref`

### 6.1 Kconfig

```
config ADC_STM32_VREFINT_CALIBRATE
	bool "Measure VREF+ from VREFINT at init/calibrate"
	depends on ADC_STM32
	depends on DT_HAS_ST_STM32_VREF_ENABLED
	default y
```

When enabled and the `vref:` node’s ADC is okay:

- Install `ref_internal_get` / `ref_internal_set` on **all** STM32 ADC instances.
- Perform VREFINT measurement from the ADC named in `vref:` `io-channels`.

When disabled or no `vref:` node: pointers NULL; static `vref-mv` only; set →
`-ENOTSUP`.

Does **not** require `CONFIG_STM32_VREF` (sensor may remain disabled).

### 6.2 Devicetree inputs (from `st,stm32-vref`)

| Property | Role |
|---|---|
| `io-channels` | VREFINT-owning ADC + channel id |
| `nvmem-cells` / OTP mapping | `VREFINT_CAL` |
| `vrefint-cal-mv` | Factory VREF+ (mV) |
| `vrefint-cal-resolution` | Shift to 12-bit measurement |

Controller property `vref-mv`: per-instance **fallback** for `api.ref_internal`.
Fix today’s `DT_INST_PROP(0, vref_mv)` quirk so each instance uses its own
property for the static field (measured/set cache still shared via getters).

### 6.3 Shared cache

```c
static struct {
	struct k_mutex lock;
	uint16_t mv;
	bool valid; /* true after successful measure or set */
} stm32_adc_vref;
```

- **Get:** if `valid` → `mv`; else → that device’s `api.ref_internal` (DT).
- **Set (any STM32 ADC):** reject `vref_mv == 0` with `-EINVAL`; else store and
  mark valid.
- **Measure (owner only):** on success update cache; on failure leave prior
  valid value, or remain invalid (DT fallback).

Document that the cache is **rail-global** across ADC instances.

### 6.4 Measurement procedure

Align with `stm32_vref` sensor (12-bit):

1. Ensure ADC ready / take runtime PM if applicable.
2. Setup VREFINT channel (`ADC_GAIN_1`, `ADC_REF_INTERNAL`, long acquisition).
3. Enable `LL_ADC_PATH_INTERNAL_VREFINT` (+ stabilization delay).
4. `adc_read` (internal helper or equivalent one-shot; avoid recursion deadlocks
   with `adc_context` — prefer a dedicated low-level conversion path used from
   init/calibrate, not a nested public `adc_read` from within an active sequence).
5. Disable VREFINT path when done (unless injected-mode policy says otherwise).
6. `mv = (cal_mv * (vrefint_cal >> shift)) / raw`.

**When:**

- Init of VREFINT-owning ADC (after HW offset calibration path as appropriate).
- `sequence.calibrate == true` on that owning ADC (in addition to existing
  offset/linearity calibration).
- Non-owner `calibrate`: existing HW cal only; no VREFINT refresh.

### 6.5 Stream / RTIO

Replace compile-time-only `STM32_ADC_VREF_MV` in stream headers with the live
value from the getter/cache so streamed frames match `adc_ref_internal()`.

### 6.6 Power management

Do **not** automatically re-measure on PM resume (preserves app `set`). Apps may
call calibrate or set again if the rail may have changed.

## 7. Error handling

| API / path | Condition | Behavior |
|---|---|---|
| `adc_ref_internal_set` | No setter | `-ENOTSUP` |
| `adc_ref_internal_set` | `vref_mv == 0` | `-EINVAL` |
| `adc_ref_internal_set` | OK | `0`, cache updated |
| Measure | raw 0 / ADC error / cal read fail | Log; cache unchanged if valid; else DT fallback; **ADC init still succeeds** |
| `adc_ref_internal` | cache valid | cached mV |
| `adc_ref_internal` | cache invalid | DT `ref_internal` |
| Concurrency | get/set/measure | mutex around shared cache |

## 8. Testing

### 8.1 API / unit

- Getter preferred over static field; NULL getter → static.
- Setter NULL → `-ENOTSUP`; zero → `-EINVAL`; success visible via get.
- `adc_raw_to_millivolts_dt` with `ADC_REF_INTERNAL` uses getter value.

### 8.2 STM32 integration (HW or `platform_allow`)

1. After boot, `adc_ref_internal(adc)` ≈ `st,stm32-vref` sensor (± tolerance).
2. With two ADCs enabled, getters return the same value.
3. `set` on non-owner updates both getters and mV conversion.
4. `calibrate` on owner overwrites a prior `set`.
5. Feature off: no getter/setter; DT `vref-mv` only.

### 8.3 Build CI

- Build with feature on/off across representative STM32 series that have `vref:`.

### 8.4 Sample

- Small addition to ADC or `soc_voltage` sample: print DT fallback, measured
  `adc_ref_internal`, demonstrate optional set.

## 9. Files to touch (implementation)

| Area | Paths |
|---|---|
| Common API | `include/zephyr/drivers/adc.h` (+ syscall/header mirrors if required) |
| STM32 driver | `drivers/adc/adc_stm32.c`, `drivers/adc/Kconfig.stm32` |
| Docs | ADC API doxygen; STM32 ADC binding help text for `vref-mv` fallback role |
| Tests | `tests/drivers/adc/…` and/or new STM32-focused case |
| Sample | `samples/drivers/adc/…` or `samples/sensor/soc_voltage/…` |

Emulator may optionally implement get/set for host tests (`adc_emul`).

## 10. Migration & compatibility

- Default `ADC_STM32_VREFINT_CALIBRATE=y` when `st,stm32-vref` is enabled changes
  millivolt results vs blind 3300 DT assumption — **more accurate**, may shift
  numbers slightly for apps that assumed exact 3300.
- Apps that already compensate with the sensor can drop double correction once
  they trust `adc_ref_internal()`.
- `st,stm32-vref` sensor remains available for direct voltage reporting.

## 11. Future work (out of this slice)

- Shared helper used by both `adc_stm32` and `stm32_vref` sensor.
- Optional “sticky app set” bit so `calibrate` does not overwrite until cleared.
- Per-device external references if a product has truly independent VREF+ pins.
- Broader common-API adoption by other vendors with measurable internal refs.

## 12. Open implementation notes

- Avoid deadlock: VREFINT measure during init/calibrate must not re-enter
  `adc_context` in a way that takes the same lock twice; use an internal
  conversion helper.
- Userspace: confirm whether `adc_ref_internal_set` needs `__syscall` wrapping.
- Confirm series without `st,stm32-vref` (e.g. F1) remain on static `vref-mv`
  only via Kconfig `depends`.
