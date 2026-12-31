# December 30–31, 2026: `nvme.noacpi=1` follow-up

## Summary

On 2026-12-30, lid-close suspend was restored and the kernel command line was
changed to include `nvme.noacpi=1`. With that flag, the kernel no longer logs
the `StorageD3Enable` "simple suspend" quirk. Three battery sleeps recorded
(two short and one 9 h 16 min overnight):

- approximately **0.4–0.5 W** average drain,
- **0.7–0.8% per hour**, and
- **100% S0ix residency**.

The overnight sleep measured 0.4 W / 0.7% per hour. The user-reported drain
before the flag was approximately **3.9% per hour**.
The flag is therefore a demonstrated workaround on this machine. It does not
identify whether the underlying fault is in Framework's ACPI/root-port policy,
the Micron 2200S D3hot behavior, or Linux's handling of the combination.

## Configuration changes

### Lid-close action

The active logind drop-in had set `HandleLidSwitch=poweroff` while on battery,
overriding existing `suspend` drop-ins. It was replaced with a drop-in setting
`HandleLidSwitch=suspend`; external-power and docked actions remained
`suspend`, matching the effective configuration before the change. The old
drop-in was retained as a non-`.conf` backup and `systemd-logind` was reloaded.
This change is independent of the kernel parameter.

### Kernel command line

`nvme.noacpi=1` was appended to the default kernel command line in
`/etc/default/limine` and the Limine entries were regenerated with
`limine-update`. Both installed kernel images were rebuilt. The running kernel
for the measurements remained `7.3.6-arch1-2` on Omarchy 4.6.3-1.

After reboot:

- `/proc/cmdline` included `nvme.noacpi=1`;
- `/sys/module/nvme/parameters/noacpi` reported `Y`;
- the kernel log no longer contained
  `nvme 0000:a9:00.0: platform quirk: setting simple suspend`.

The default boot without the flag had logged that exact quirk message.

## Measurements

The values below come from the Omarchy sleep hook in
`/var/lib/omarchy/sleep-history.tsv`. All three rows are `s2idle`, on battery
(`ac_plugged=0`), with the lid closed, and occurred in the same boot after the
flag was enabled and the machine rebooted. The hook records wall duration from
`CLOCK_BOOTTIME`, battery energy change, and S0ix residency.

| Sleep ended (CET) | Duration | Battery drop | Energy | Drain rate | Average power | S0ix |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 2026-12-30 22:15:39 | 946 s | 0.2% | 0.12 Wh | 0.8%/h | 0.5 W | 100% |
| 2026-12-30 23:00:15 | 1849 s | 0.4% | 0.25 Wh | 0.8%/h | 0.5 W | 100% |
| 2026-12-31 08:28:19 | 33,360 s (9 h 16 min) | 6.4% | 3.79 Wh | 0.7%/h | 0.4 W | 100% |

Check: `0.12 Wh / (946 / 3600 h) = 0.46 W` and
`0.25 Wh / (1849 / 3600 h) = 0.49 W`, both reported to one decimal place as
0.5 W. `3.79 Wh / (33360 / 3600 h) = 0.41 W`, reported as 0.4 W. The
percentage rates similarly calculate to 0.76, 0.78, and 0.69%/h, reported as
0.8%, 0.8%, and 0.7%/h. The overnight sleep ran from 23:12:19 on December 30
to 08:28:19 on December 31, and was consistent with the two short sleeps.

A six-second `s2idle` row (S0ix 58%) was also recorded before these sleeps.
It is excluded from the table because its duration is too short to produce a
meaningful power rate.

### Baseline limitation

No pre-change battery row long enough to calculate a drain rate was retained in
`sleep-history.tsv`; the only older row is a three-second AC test. The
approximately 3.9%/h baseline is therefore the user's observation, not a
matched counter record in this repository. The November measurements found
about 1.5 W interval-average drain under different measurement and experiment
conditions; they are not directly interchangeable with the December hook
values.

## Observed relevant state

- SSD: Micron 2200S, model `MTFDHBA256TCK-1AS1AABHA`, firmware `HPS0V23`
- PCI address: `0000:a9:00.0`; ACPI path `\_SB_.PC00.RP01.PXSX`
- PCIe ASPM on the NVMe link: `l1_aspm=1`, `l1_1_aspm=1`, `l1_2_aspm=1`
- BIOS: 03.06; no BIOS or SSD firmware change was made for this follow-up

## Interpretation

### What this establishes

1. On this configuration, removing the firmware `StorageD3Enable` "simple
   suspend" path changes sleep behavior. With the default path, the kernel
   applied `NVME_QUIRK_SIMPLE_SUSPEND` and the user observed about 3.9%/h drain.
   With `nvme.noacpi=1`, the quirk message was absent and drain was 0.7–0.8%/h
   with 100% S0ix across three sleeps, including the overnight sleep.
2. The earlier ACPI root-port D0 policy is not, by itself, sufficient to
   produce the observed high drain. The root-port `_S0W` policy is unchanged by
   `nvme.noacpi=1`; the flag changes the NVMe driver's suspend path while the
   SSD remains in D0 and uses a host-managed NVMe power state with ASPM active.
3. The earlier `RD3C=2` experiment and the GPIO mismatch are not required for
   this workaround. Those firmware questions remain open and unchanged.

### What this does not establish

1. It does not prove whether the defect belongs to Framework firmware, Micron
   drive firmware, or Linux NVMe/ACPI handling. It establishes an interaction
   and a working configuration on one machine.
2. It does not show that the system reached `S0i2.2`. The sleep hook reports
   overall S0ix residency; it does not distinguish `S0i2.1` from `S0i2.2`. The
   earlier observation that `S0i2.2` increments were zero was not re-measured
   here.
3. It is not a randomized or multi-device experiment, and all three sleeps
   occurred in the same post-change boot. The 9 h 16 min overnight sleep is
   consistent with the shorter tests, but the pre-change baseline is
   user-reported, and battery and residency interval averages include awake
   transitions.
4. It does not establish that `nvme.noacpi=1` is safe or beneficial on other
   Framework 13 models, BIOS versions, SSDs, or firmware versions. The same
   flag made a Framework Laptop 12 case worse when firmware kept the root port
   in D0 while the SSD stayed in D0.

## Relationship to the November investigation

The November work established that the root port was kept in ACPI D0, the SSD
was selected as D3hot, the system reached `S0i2.1` but not `S0i2.2`, and a
temporary `RD3C=2` change did not enable `S0i2.2` or demonstrate a power
benefit. None of those tests changed `nvme.noacpi` or the NVMe suspend path.

The December result points to the `StorageD3Enable`/simple-suspend path as the
dominant factor in the observed drain on this machine. It does not answer why
that path is inefficient or confirm a firmware defect.

## Next steps and reporting

- Keep `nvme.noacpi=1` as the current workaround, pending a firmware or kernel
  fix.
- The 9 h 16 min overnight sleep is consistent with the shorter tests; recheck
  after a second post-change boot and after any kernel or firmware update.
- If reporting upstream, the primary venue is Framework's firmware issue
  tracker: the ACPI `StorageD3Enable` advertisement and supported SSD/firmware
  combination are under Framework's control. A Linux NVMe quirk is a possible
  fallback if firmware will not change.
- The unrelated but similar ThinkPad T16 Gen 3 report and the later Dell XPS 13
  7390 NVMe quirk show that this class of `StorageD3Enable`/D3hot failure and
  workaround exists on other platforms.

## Evidence

Selected sanitized values are in [evidence/nvme-noacpi.txt](evidence/nvme-noacpi.txt).
The November data and limitations remain in [REPORT.md](REPORT.md),
[FOLLOWUP.md](FOLLOWUP.md), and [METHODOLOGY.md](METHODOLOGY.md).

## References

- [Ubuntu bug 2171322: ThinkPad T16 Gen 3 Core Ultra s2idle stuck in C2, fixed by nvme.noacpi=1](https://bugs.launchpad.net/bugs/2171322).
- [Framework Laptop 12 StorageD3Enable/s2idle report where nvme.noacpi=1 did not help](https://community.frame.work/t/high-power-drain-when-suspended-due-to-acpi-table-with-workaround/85433).
- [Linux v7.0 NVMe PCI suspend path](https://github.com/torvalds/linux/blob/v7.0/drivers/nvme/host/pci.c).
