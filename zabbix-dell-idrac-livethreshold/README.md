# Dell iDRAC by SNMP: Live Threshold Edition

A Zabbix template for monitoring Dell PowerEdge servers via iDRAC over SNMP, built on top of the official Zabbix "Dell iDRAC by SNMP" template. Its distinguishing feature: **temperature triggers compare against each host's real, iDRAC-configured thresholds polled live over SNMP**, instead of against a single static macro value applied uniformly across a whole fleet.

It also adds **fan-group (cooling unit) redundancy monitoring**, which the stock template does not cover.

Requires **Zabbix 7.0 or later**.

---

## Why this exists

The stock Dell iDRAC template compares every server's ambient temperature against one shared macro value (e.g. `{$TEMP_WARN:"Ambient"}` = 30 °C). But Dell's factory thermal thresholds are **not uniform**. The iDRAC calculates them per host based on CPU count, drive type (HDD vs SSD), and chassis thermal profile. A dual-CPU, all-SSD hypervisor gets a tighter thermal budget than an older single-CPU box, and Dell sets their warning/critical points accordingly.

The practical consequence: if your monitoring compares a real 28 °C reading against a macro that says "warn at 30" while the hardware itself is actually configured to warn at 38, you get alerts that don't match reality, including a warning that latches open against a threshold the hardware never agreed to and won't clear until the temperature drops below a line that has nothing to do with the server's real limits.

This template fixes that by reading the thresholds the iDRAC already knows, directly from the same SNMP table the temperature readings come from.

---

## What it does

### Temperature: live thresholds with graceful fallback

For each discovered temperature probe (ambient/inlet and CPU), the template polls the configured thresholds live from `temperatureProbeTable`:

| Threshold | OID column | Notes |
|---|---|---|
| Upper Critical | `.700.20.1.10` | |
| Upper Warning (non-critical) | `.700.20.1.11` | |
| Lower Warning (non-critical) | `.700.20.1.12` | Collected for visibility; no trigger by default |
| Lower Critical | `.700.20.1.13` | Signed, legitimately negative on ambient probes (e.g. −7 °C) |

Triggers compare the live reading against these polled values with a 3-degree hysteresis band on recovery (preventing flapping). Every threshold trigger is wrapped in a `nodata()` guard: **if a given threshold OID is unsupported on a particular host or iDRAC generation, the trigger automatically falls back to the corresponding macro** (`{$TEMP_CRIT:"Ambient"}`, etc.) rather than breaking. On tested hardware the live values always win and the macros stay dormant.

### CPU warning: matched to Dell's actual behavior

iDRAC7 exposes all four threshold columns for CPU probes, including a live warning threshold. **iDRAC9 exposes only upper and lower *critical* for CPU, providing no CPU warning threshold at all** (confirmed in both the iDRAC web GUI and via `snmpwalk`).

Rather than invent a synthetic warning number for iDRAC9, the CPU warning trigger is designed to mirror what Dell actually provides:

- **When the live CPU warning threshold exists (iDRAC7):** the trigger uses it directly.
- **When it does not (iDRAC9):** the numeric branch is suppressed entirely (no fabricated setpoint) and the trigger relies solely on the iDRAC's own `nonCriticalUpper` status enum. So a CPU warning still fires if and only if Dell's own logic raises one.

The net effect on iDRAC9 is that CPU temperature is critical-governed by design, exactly as Dell intended, with a status-driven warning as a bonus if the hardware itself ever flags one.

> **Expected behavior:** on iDRAC9 hosts, the "CPU Upper warning threshold" and "CPU Lower warning threshold" items will show as *unsupported* in Latest Data. This is correct (Dell does not publish those values on iDRAC9), not a misconfiguration.

### Fan redundancy (cooling unit) monitoring

New in this template. A Cooling Unit discovery rule (`coolingUnitTable`, `.700.10`) monitors fan-group redundancy:

- **Cooling unit overall status** → HIGH trigger on critical / non-recoverable.
- **Redundancy status** → WARNING trigger on **degraded** or **lost** (a fan has failed but the system may still be cooling on the survivors).

The redundancy warning deliberately does **not** fire on the `unknown` or `notRedundant` states, because a single-fan chassis reports one of those as its normal baseline, and alerting on them would be a false positive on non-redundant hardware. Chassis with no cooling-unit table at all (typical of single-fan systems) simply discover nothing here: no phantom items, no false alarms.

---

## Tested hardware

Every threshold column and behavior in this template was verified by walking the actual SNMP tree on live hardware, not assumed from documentation.

| Generation | Chassis | CPUs | Drives | Ambient thresholds live? | CPU crit live? | CPU warn live? | Cooling-unit table? |
|---|---|---|---|---|---|---|---|
| iDRAC7 | PowerEdge T320 | 1 | Mixed SSD/HDD | Yes | Yes | **Yes** | No (single fan) |
| iDRAC9 | PowerEdge T440 | 1 | HDD | Yes | Yes | No (Dell omits) | Yes |
| iDRAC9 | PowerEdge T440 | 2 | SSD | Yes | Yes | No (Dell omits) | Yes |

All three share the same base OID tree (`1.3.6.1.4.1.674.10892.5`) and identical temperature-table column layout. The template handles both generations from a single import: the `nodata()` fallbacks and LLD presence/absence behavior absorb the per-generation differences automatically.

Other iDRAC generations (iDRAC8, newer iDRAC9 firmware, iDRAC10) are likely compatible given the shared MIB, but are **unverified**. If you run one, a quick `snmpwalk` against `1.3.6.1.4.1.674.10892.5.4.700.20` will confirm the column layout matches before you rely on it.

---

## Installation

1. In Zabbix: **Data collection → Templates → Import**.
2. Upload `templates/template_dell_idrac_snmp_livethreshold.yaml`.
3. Link the template **Dell iDRAC by SNMP LiveThreshold** to your iDRAC hosts.
4. Ensure each host has an SNMPv2 interface and the `{$SNMP_COMMUNITY}` macro set (inherited from the standard SNMP interface configuration).

Discovery runs hourly by default; temperature readings poll every 3 minutes and thresholds hourly (thresholds change rarely, so there's no benefit to polling them fast).

### Verifying it works

After the first discovery cycle, filter Latest Data on the host for `inlet` (or `temp`). You should see the four ambient threshold items populate with the same values shown in the iDRAC web GUI (**iDRAC Settings → Thermal → Temperature Probes**). If they match, the live-threshold path is working.

---

## Macros

Most macros are inherited from the base Zabbix template. The temperature macros below act as **fallback values only**: they are used solely when the corresponding live-threshold OID is unsupported on a host. On tested hardware they stay dormant.

| Macro | Default | Role |
|---|---|---|
| `{$TEMP_CRIT:"Ambient"}` | 35 | Fallback if ambient upper-critical OID missing |
| `{$TEMP_WARN:"Ambient"}` | 30 | Fallback if ambient upper-warning OID missing |
| `{$TEMP_CRIT_LOW:"Ambient"}` | 5 | Fallback if ambient lower-critical OID missing (real value is often negative) |
| `{$TEMP_CRIT:"CPU"}` | 90 | Fallback if CPU upper-critical OID missing |
| `{$TEMP_CRIT_LOW:"CPU"}` | 5 | Fallback if CPU lower-critical OID missing |
| `{$COOLING_UNIT_CRIT_STATUS:"critical"}` | 5 | Cooling-unit status enum for "critical" |
| `{$COOLING_UNIT_REDUNDANCY_WARN_STATUS:"degraded"}` | 4 | Redundancy enum for "degraded" |
| `{$COOLING_UNIT_REDUNDANCY_WARN_STATUS:"lost"}` | 5 | Redundancy enum for "lost" |

There is intentionally **no** `{$TEMP_WARN:"CPU"}` macro; see the CPU warning design note above.

---

## Design decisions

A short log of the non-obvious choices, for anyone forking or reviewing:

- **Live thresholds over static macros.** The whole point. Dell computes per-host thresholds; mirroring them is more correct than any single fleet-wide number.
- **`nodata()` fallback rather than assuming OIDs exist.** Keeps one template working across generations that expose different columns, and future-proofs against firmware that adds or removes columns.
- **No synthetic CPU warning on iDRAC9.** Dell deliberately omits a CPU warning tier there; the template matches that rather than inventing a number, relying on the iDRAC's own status enum instead.
- **Signed lower-critical.** Ambient lower-critical is legitimately negative (e.g. −7 °C). The GUI may render the sign ambiguously; SNMP is authoritative and the template treats it as signed.
- **Fan redundancy ignores non-redundant baselines.** A single-fan box reporting `unknown`/`notRedundant` is normal, not an alert condition. Only a transition to `degraded`/`lost` warns.

---

## License

MIT, see [LICENSE](LICENSE). Attribution appreciated but not required.

Built by Josh Hearne / Hearne Technologies. Forked from the official Zabbix "Dell iDRAC by SNMP" template (generated by Zabbix's "Templator" tool).
