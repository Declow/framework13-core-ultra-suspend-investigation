# Evidence collection and publication scope

## Initial collection (November 13)

All observations were collected on the configuration listed in the report.

1. Restored lid-close suspend and verified logind's active actions.
2. Read battery energy/charge counters before and after user-initiated sleep.
3. Compared suspend duration with `last_hw_sleep` and Intel PMC residency
   counters; inspected logs for unexpected wakeups.
4. Removed the HDMI Gen 3 expansion module for a further battery-only test.
5. Collected temporary PCI PM debug messages and suspend/resume callback events.
6. Used temporary function-entry/return probes to observe ACPI state selection.
   Entry and return events were associated within the same callback/task;
   unrelated interleaved activity was not treated as part of that call.
7. Copied ACPI tables read-only and decompiled them with ACPICA `iasl`.
8. Used a small read-only kernel module to evaluate selected existing integer
   objects and GPIO packages via `acpi_evaluate_integer` /
   `acpi_evaluate_object`.
9. In a second read-only inspection, evaluated `\_SB.GNUM` with the observed
   descriptors and a comparison descriptor for B06. Inspection of GNUM showed
   that it decodes descriptor-table data without writing GPIOs.
10. Compared the resulting GPIO numbers against selected live pinctrl entries
    and independently maintained platform sources.

The read-only module was restricted to the exact model and BIOS and built
against the running kernel's matching headers. It did not load ACPI tables,
call power methods, write PCI configuration, or toggle GPIOs. It was
unloaded immediately after each inspection.

Loading unsigned out-of-tree code marks the kernel as tainted, even when the
module only inspects data. This marker remains until reboot; unloading alone
does not clear it.

Temporary trace instances, function probes, diagnostic latch settings, and
dynamic-debug settings were cleaned up. The focused capture's cleanup
reported no errors.

## What was not done in the November work

- No replacement GPIO assignments or direct PCI power-register writes.
- No BIOS flash or firmware-setting modification.
- No NVMe feature, ASPM, or boot-parameter change. (The December 30–31
  follow-up later added `nvme.noacpi=1`.)
- No boot-time module loading or persistent experimental installation.
- No claim that measured battery draw is entirely caused by the SSD/root port.
- No independent multi-machine or alternate-SSD reproduction.

The initially proposed ACPI helper was not loaded. A separate, board-specific
temporary helper was subsequently built and loaded for the November 14
experiment described below. Executable artifacts remain outside this repository.

## Follow-up collection (November 14–15)

- A local capture service recorded pre/post snapshots around manually requested
  sleep. A logind delay inhibitor allowed the pre-suspend snapshot to complete.
  `CLOCK_BOOTTIME` minus `CLOCK_MONOTONIC` interval differences estimate suspended
  time; `last_hw_sleep` and PMC deltas are separate hardware observations.
- Temporary tracefs instances and kprobes captured PMC/MEI callback boundaries.
  Member offsets came from running-kernel/module BTF. Register-map offsets were
  cross-checked against the live driver before declaring readiness.
- Later probes included all 14 latched requirement registers and latch-control
  values on both PMCs. Debugfs latch selection affects the primary PMC; the
  second PMC remained in C10 mode. Early resume is not a continuous in-sleep
  measurement and cannot exclude an earlier hardware relatch.
- The stock kernel was already installed. Matching headers were installed to
  build the experimental module. The same OS installation and BIOS were used.
- The RD3C helper checked exact DMI/BIOS, recorded ACPI values and GPIO packages,
  loaded a temporary SSDT method, set only RP01.RD3C from 1 to 2, and verified
  root/child `_S0W=4`. The SSD held the mounted running system. No GPIO
  descriptors were substituted; this allowed firmware to use its existing
  sequence and was not a validation of that sequence.
- `pci_dev.current_state` was sampled at `pci_pm_resume_noirq` entry, before
  that device's resume callback restored it. Value 4 is Linux's recorded
  D3cold state, not a physical supply-voltage measurement.
- A PM notifier restored RD3C after suspend. Service cleanup unloaded the module
  and helper table. Recorded cleanup had no errors. The generic capture
  `ready.json` still said "no power-policy changes" during this experiment:
  that stale wording described the inner capture, not the wrapper's override.
  The module log is the evidence for the actual policy change.
- A separate capture changed `ltr_ignore_all_suspend` from Y to N immediately
  before sleep, verified N in snapshots, and restored Y afterward.
- The radio-disabled sleep used the existing monitor and a subsequent PMC read,
  not a dedicated boundary capture. The user confirmed both radios were disabled
  for sleep and re-enabled afterward; their disabled state was not instrumented.
- All six dedicated captures completed and restored their diagnostic latch with
  no reported cleanup errors. Boundary trace statistics reported no buffer overruns.

See [FOLLOWUP.md](FOLLOWUP.md) for interpretations and limitations.

## December 30–31 follow-up

- The active logind drop-in for battery lid close was changed from `poweroff`
  to `suspend`. The old drop-in was backed up under a non-`.conf` name, the
  new drop-in was installed, and `systemd-logind` was reloaded. The effective
  `HandleLidSwitch` was checked with `systemd-analyze cat-config`.
- `nvme.noacpi=1` was appended to the default `KERNEL_CMDLINE` in
  `/etc/default/limine`; the previous file was backed up. `limine-update`
  rebuilt both installed kernel images (7.3.10-6-omarchy and 7.3.6-arch1-2)
  and updated the Limine entries. The machine was rebooted.
- The measurements ran on kernel `7.3.6-arch1-2` with Omarchy 4.6.3-1. The
  booted command line contained `nvme.noacpi=1`, and
  `/sys/module/nvme/parameters/noacpi` reported `Y`. The journal from the
  preceding default boot contained the `platform quirk: setting simple
  suspend` line; a `journalctl -k -b` search on the rebooted boot returned no
  match.
- Drain values came from the existing Omarchy sleep-stat hook and its history
  file, not from new instrumentation. The hook derives duration from
  `CLOCK_BOOTTIME`, battery energy from energy/charge counters, and `s0ix_pct`
  from hardware residency counters. It reports rate columns only for sleeps of
  at least 300 seconds.
- Three post-change battery rows (946 s, 1849 s, and 33,360 s / 9 h 16 min)
  were used. They occurred in the same boot after the flag was enabled and the
  machine rebooted; a second post-change boot was not tested. A six-second row
  was excluded as too short for a rate. The roughly 3.9%/h pre-change baseline
  is a user observation; no matching long battery row was retained in the
  history file. No PMC substate counters were captured during these three
  sleeps, so the 100% S0ix figure does not identify `S0i2.1` versus `S0i2.2`.
- No BIOS update, SSD firmware update, SSD swap, alternate-machine test, or
  direct power-rail measurement was performed for this follow-up. The
  `nvme.noacpi=1` setting remains active.

## Evidence formatting

- `acpi-probe.txt` preserves the selected ACPI probe output without host details.
- `pinctrl.txt` contains only the three relevant pin entries from each view.
- `suspend-decisions.txt` contains selected actual trace event text, grouped
  by the device's noirq suspend callback. Kernel pointer arguments are replaced
  with `<pointer omitted>`; task/CPU columns and unrelated events are omitted.
  Trace-clock timestamps and function offsets are retained.
- The report's battery and PMC tables transcribe relevant numeric readings.
- `followup.txt` contains a numeric transcription of all six dedicated captures,
  selected actual trace lines without task/CPU columns, and selected module
  messages without hostname or raw kernel pointers. Mask/control summaries
  are extracted field values, not complete original event lines.
- The radio-test readings are transcribed from the monitor and the subsequent
  read-only PMC query. Its cumulative counters are not represented as per-cycle
  substate deltas.
- `nvme-noacpi.txt` contains sanitized command-line/module facts, selected
  journal lines, link-state values, the relevant sleep-history rows, and
  derived rate checks. It omits the full kernel command line, which contains
  filesystem identifiers, and contains no host or user names.

Full ACPI tables and journals remain outside this repository. This intentionally
limits independent review of all firmware branches; the report's ACPI-flow
descriptions are interpretations of the local decompilation, not a substitute
for maintainer review of the complete firmware.

No serial numbers, filesystem identifiers, usernames, hostnames, network
configuration, or authentication data are included.

## Original decompilation locations

These line ranges identify the original local decompilation for a future
maintainer review. They are not links to files included in this repository;
table numbering and line positions can differ with another dump or disassembler.

| Local table | Lines | Content |
| --- | --- | --- |
| DSDT | 33459–33524 | RP01 initialization and STD3 copy |
| SSDT19 | 694–733 | Reset/power packages and root-port `_S0W` |
| SSDT19 | 865–903 | RTD3 resource gating |
| SSDT19 | 923–1025 | PON / POFF sequencing |
| SSDT19 | 1053–1101 | Storage-child power methods |
| DSDT | 13306–13524 | GPCM GPIO descriptor table |
| DSDT | 13654–13725 | GPIO descriptor selection and decoding |
| DSDT | 13865–13876 | SGOV GPIO output write |
| DSDT | 86018–86043 | PIN helpers |
