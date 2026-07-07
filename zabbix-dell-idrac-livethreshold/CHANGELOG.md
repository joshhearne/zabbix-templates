# Changelog

All notable changes to this template are documented here. This project adheres to
[Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-07-07

First public release. Requires Zabbix 7.0 or later.

### Added
- **Live temperature thresholds.** Ambient/inlet and CPU temperature triggers now compare
  against each host's real iDRAC-configured Warning/Critical thresholds, polled live from
  `temperatureProbeTable` (OID columns `.10`/`.11`/`.12`/`.13`), instead of static macros.
  New item prototypes poll Upper Critical, Upper Warning, Lower Warning, and Lower Critical
  per discovered probe.
- **`nodata()` fallback logic** on every threshold trigger. If a threshold OID is unsupported
  on a given host or iDRAC generation, the trigger automatically falls back to the
  corresponding macro rather than breaking.
- **Fan-group (cooling unit) redundancy monitoring.** New Cooling Unit discovery rule
  (`coolingUnitTable`, `.700.10`) with items for cooling-unit status, redundancy status, and
  devices-required-for-redundancy, plus triggers for critical cooling-unit status (HIGH) and
  degraded/lost redundancy (WARNING).
- **`IDRAC-MIB-SMIv2::redundancyStatus` value map** (full/degraded/lost/etc.) for the new
  redundancy status item.
- Fallback/config macros: `{$TEMP_CRIT:"CPU"}`, `{$TEMP_CRIT_LOW:"CPU"}`,
  `{$COOLING_UNIT_CRIT_STATUS:*}`, `{$COOLING_UNIT_REDUNDANCY_WARN_STATUS:*}`.

### Changed
- CPU warning trigger redesigned. Uses the live CPU warning threshold where the iDRAC exposes
  one (iDRAC7); where it does not (iDRAC9, which publishes no CPU warning threshold at all),
  the numeric branch is suppressed and the trigger relies solely on the iDRAC's own
  `nonCriticalUpper` status enum. No synthetic CPU warning setpoint is fabricated.
- Temperature event names now report the actual threshold that tripped rather than a fixed
  macro value.
- Template renamed to **Dell iDRAC by SNMP LiveThreshold** to reflect that a single template
  handles both iDRAC7 and iDRAC9 (a separate legacy template proved unnecessary: both
  generations share the same MIB tree and temperature-table layout).

### Removed
- `{$TEMP_WARN:"CPU"}` macro. No longer referenced by any trigger after the CPU warning
  redesign (see above).

### Verified on
- iDRAC7 - PowerEdge T320 (1 CPU, mixed SSD/HDD)
- iDRAC9 - PowerEdge T440 (1 CPU, HDD)
- iDRAC9 - PowerEdge T440 (2 CPU, SSD)

All against Zabbix 7.0.x.
