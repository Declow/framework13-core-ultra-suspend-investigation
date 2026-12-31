# Framework Laptop 13 Core Ultra: suspend-power investigation

Investigation of `s2idle` battery drain on a Framework Laptop 13 (Intel Core
Ultra Series 1), BIOS 03.06.

**Status (2026-12-31): a demonstrated workaround on this machine.**
`nvme.noacpi=1` removes the firmware `StorageD3Enable` "simple suspend" path
and reduced measured battery sleep drain to approximately **0.4–0.5 W / 0.7–0.8%
per hour with 100% S0ix residency** across three sleeps, including a 9 h 16 min
overnight sleep at 0.4 W / 0.7% per hour. This is a workaround, not a firmware
root-cause fix; the earlier S0i2.2 and RTD3/GPIO questions remain open.

The original November investigation measured approximately **1.5 W
interval-average battery drain** and did not test `nvme.noacpi=1`. The December
30–31 follow-up is documented in [NVME_NOACPI.md](NVME_NOACPI.md).

## Main findings

1. **`nvme.noacpi=1` removes the high-drain "simple suspend" path here.** The
   default boot logs `nvme 0000:a9:00.0: platform quirk: setting simple suspend`;
   with the flag that message is absent. Three battery sleeps measured
   0.4–0.5 W / 0.7–0.8% per hour with 100% S0ix; the 9 h 16 min overnight
   sleep measured 0.4 W / 0.7% per hour. User-reported drain before the flag
   was about 3.9% per hour. See [NVME_NOACPI.md](NVME_NOACPI.md).
2. **The system enters hardware low-power sleep.** November controlled tests
   recorded approximately 99.8% hardware sleep residency without unexpected
   full wakeups. `S0i2.1` accumulates residency; `S0i2.2` remains zero. The
   December hook reports 100% overall S0ix, which does not establish that
   S0i2.2 was entered.
3. **Default ACPI policy explicitly selects D0 for the SSD's PCIe root port.** A focused trace
   records `acpi_pm_device_sleep_state(maximum=4)` returning `0` for
   `0000:00:1c.0`. The SSD itself is assigned D3hot.
4. **The original storage policy is `STD3=1`, `RP01.RD3C=1`.** In the decoded
   firmware, `RD3C=2` would permit D3cold and activate the generic RTD3 sequence.
5. **The generic sequence has a GPIO mismatch that needs review.** Its live
    reset/power descriptors decode to **GPP_D02 / GPP_D05**, whereas independent
    coreboot Marigold sources identify **GPP_B06** as SSD reset and mark those
    D-group pins not connected. Live pinctrl data corroborates the pin decoding.
6. **Subsequent November comparisons did not enable S0i2.2.** Stock Arch 7.2.11,
   S0i2.1-targeted latching, temporary `RD3C=2`, disabling blanket LTR ignoring,
   and a user-reported Wi-Fi/Bluetooth-disabled sleep all left S0i2.2 at zero.
   With `RD3C=2`, Linux recorded both SSD and root port as D3cold at resume entry;
   physical power removal was not independently verified.

**Still not established:** why the `StorageD3Enable`/D3hot path drains so much
on this combination, why S0i2.2 remains absent, or whether the workaround is
equally effective and safe on other units, BIOS versions, or SSDs. The December
results are three sleeps in one post-change boot on one machine, with a
user-reported pre-change drain baseline, not a randomized battery-power
experiment. This is not evidence of an SSD hardware defect or proof of a
confirmed vendor bug.

## Contents

- [Detailed report](REPORT.md): hardware, measurements, firmware logic, GPIO
  analysis, limitations, and questions for firmware maintainers.
- [December 30–31 follow-up](NVME_NOACPI.md): `nvme.noacpi=1` changes,
  measurements, evidence limitations, and relationship to the earlier findings.
- [December evidence](evidence/nvme-noacpi.txt): sanitized sleep rows, kernel
  log observations, and effective configuration values.
- [November 14–15 follow-up](FOLLOWUP.md): kernel comparison, latch interpretation,
  temporary RTD3 and LTR-policy tests, radio test, and remaining hypotheses.
- [Follow-up evidence](evidence/followup.txt): residency deltas and selected
  sanitized boundary/cleanup observations.
- [ACPI probe results](evidence/acpi-probe.txt): selected live values.
- [GPIO evidence](evidence/pinctrl.txt): selected live pinctrl entries.
- [Suspend decision trace](evidence/suspend-decisions.txt): selected events,
  grouped by callback, with kernel pointers and task identifiers omitted.
- [Methodology](METHODOLOGY.md): how the evidence was collected and its limits.

## Hardware

| Component | Tested configuration |
| --- | --- |
| Laptop | Framework Laptop 13 (Intel Core Ultra Series 1) |
| Board | FRANMECP02, revision A2 |
| CPU | Intel Core Ultra 5 125H |
| BIOS | 03.06, dated 2025-08-08 |
| Kernels tested | 7.3.6-arch1-2 (December); 7.2.15-1-omarchy; 7.2.11-arch1-1 |
| SSD | Micron 2200S, MTFDHBA256TCK-1AS1AABHA, firmware HPS0V23 |
| Sleep mode | `s2idle`; no `deep` option exposed |
| Investigation dates | 2026-11-13 through 2026-11-15; follow-up 2026-12-30 through 2026-12-31 |

## Safety and scope

This repository contains documentation and sanitized diagnostic excerpts,
**not an executable fix**. Do not force the mounted system disk's PCIe bridge
into D3 or copy another model's ACPI/GPIO configuration.

The [related Laptop 12 workaround](https://github.com/Ronmi/fw12-s0ix-debug)
targets different hardware. Its successful results do not validate it here.

No BIOS update or persistent ACPI/RTD3 override was performed. On 2026-12-30,
the battery lid-close action was changed from power off to `suspend`, and
`nvme.noacpi=1` was added persistently to the Limine kernel command line. The
flag is a workaround, not an executable fix; its effect and safety on other
systems are untested. A temporary board-specific helper set `RD3C=2` for one
suspend, then restored `RD3C=1` and unloaded. The original GPIO descriptors
were retained; firmware-controlled physical sequencing was not independently
verified. A separate LTR-policy test restored its original setting afterward.
Unsigned inspection and experiment modules tainted the affected boots.

Full ACPI tables, complete journals, serial numbers, filesystem identifiers,
hostnames, usernames, network details, and raw kernel pointers are not included.
Investigation and documentation were AI-assisted; interpretations require
independent review.
