# Follow-up: November 14–15, 2026

> **December 30–31 update:** A later test added `nvme.noacpi=1` and measured
> 0.4–0.5 W / 0.7–0.8% per hour with 100% overall S0ix across three sleeps,
> including a 9 h 16 min overnight sleep. See
> [NVME_NOACPI.md](NVME_NOACPI.md). That test did not re-measure `S0i2.2`;
> the November conclusion below describes the state before it.

## November conclusion

**The machine reliably reaches S0i2.1, but the cause of missing S0i2.2 remains
unidentified.** None of the individual comparisons below enabled S0i2.2.
This does not eliminate multiple simultaneous blockers or prove a vendor bug.

The temporary storage override changed Linux's recorded PCI state to D3cold,
but did not enable deeper platform sleep. It is therefore not a demonstrated
fix for this laptop. Firmware 03.06 and the Micron SSD remained unchanged.

## 1. Residency comparisons

All values below are seconds. S0i2.1 columns are per-cycle deltas; S0i2.2
increments were zero on both PMCs in every row. Exact microsecond values and
capture identifiers are in [followup evidence](evidence/followup.txt).

| Test | Kernel | Estimated suspended time | Hardware sleep | PMC0 S0i2.1 | PMC1 S0i2.1 |
| --- | --- | ---: | ---: | ---: | ---: |
| C10 baseline | Omarchy 7.2.15 | 127.987 | 126.804 | 126.787 | 126.786 |
| C10 boundary trace | Omarchy 7.2.15 | 156.623 | 155.013 | 154.990 | 154.990 |
| S0i2.1 latch | Omarchy 7.2.15 | 143.634 | 142.298 | 142.279 | 142.277 |
| Stock kernel, S0i2.1 latch | Arch 7.2.11 | 128.256 | 127.443 | 127.446 | 127.444 |
| Temporary RD3C=2 | Arch 7.2.11 | 125.571 | 124.362 | 124.334 | 124.340 |
| LTR blanket ignoring disabled | Arch 7.2.11 | 210.882 | 209.338 | 209.321 | 209.321 |

The first five captures used `ltr_ignore_all_suspend=Y`; the last used N.
The stock kernel comparison preserved the installed OS configuration. It
weakens an Omarchy-specific explanation but does not exclude shared Linux
behavior. These short, single-cycle tests do not establish improved or worsened
battery power; transition overhead and charge-counter granularity are material.

## 2. Enablement and latch interpretation

Inspection of upstream Linux v7.2.15 `intel/pmc/core.c` found that residency
and requirement tables iterate enabled modes collected from the LPM enable
register. S0i2.2 appearing in these tables supports enablement. This checks
same-version upstream source, not every distribution patch or independent
hardware eligibility condition.

The driver's documented default C10 mode captures conditions at package-C10
entry. Selecting S0i2.1 was intended to obtain a more relevant snapshot:

- PMC0 latch control was `0x80000002`, confirming the requested mode.
- PMC1 latch control remained `0x0` (C10); it was not independently reconfigured.
- Early-resume clock and signal registers matched the preceding C10 test.
- Even prerequisites for the measured S0i2.1 state appeared unmet, including
  PMC0 CPU_C10 and IOE-condition indications.

Consequently, blank requirement cells are not a proven list of causal blockers.
The test did not yield a definitive S0i2.2-blocker snapshot.

Fifteen requirements are additional for S0i2.2 compared with S0i2.1. The
unconfirmed additional conditions in both initial captures were:

| PMC | Additional conditions without latched confirmation |
| --- | --- |
| PMC0 | AON2_OFF, AON5_OFF, XTAL_LVM_OFF, XTAL_AGGR_OFF, FILTER_PLL_OFF, SOC_PLL_OFF, IOE_COND_MET_S02I2_2 |
| PMC1 | AON2_OFF, XTAL_AGGR_OFF, SOC_PLL_OFF |

The other five additional conditions had latched confirmation. Clock/power
shutdown remains an observation to explain, not an identified failing device.

## 3. Temporary storage-policy experiment

A user-authorized, board-specific module set `\_SB.PC00.RP01.RD3C=2` for one
suspend. It used a temporary runtime SSDT helper, not a persistent override.
The original reset/power packages were retained despite their documented
discrepancy. Firmware-controlled GPIO and supply behavior was not independently
measured.

Observed:

1. Before the change: RD3C=1, root `_S0W=0`, child `_S0W=3`.
2. After the change: RD3C=2, root and child `_S0W=4`.
3. At each device's `pci_pm_resume_noirq` entry, Linux's `current_state=4`
   for root port `00:1c.0` and SSD `a9:00.0`.
4. S0i2.1 accumulated approximately 124.33 seconds; S0i2.2 stayed zero.
5. NVMe resumed without a logged timeout in the captured interval. The previously
   observed `spd5118` resume errors (-6) still occurred.
6. RD3C=1 restoration was logged, the helper unloaded, and cleanup reported
   no errors. Kernel taint remains for that boot.

**Interpretation:** RD3C=2 alone was insufficient. Linux-recorded D3cold is
not independent proof of power-rail removal, so this does not fully exclude
the physical SSD path or validate the disputed GPIO mapping. One successful
resume does not establish general safety. No repeat or combined-override
experiment was performed.

## 4. Latency-request handling

With `ltr_ignore_all_suspend=Y`, early-resume values before restoration were:

- PMC0 ignore mask `0x03ffffbf`: all controllable requesters ignored except ME.
- ME raw LTR `0x08ff08ff`: snoop/non-snoop requirement bits both clear.
  The decoded display's zero is **not an asserted zero-latency demand**.
- PMC1 ignore mask `0x00fdffff`: only reserved index 17 unmasked.
- SOUTHPORT_B had an asserted 66,560 ns request at the boundary, but was ignored.

This weakens an ordinary device-LTR explanation for those captures. The
measurements are boundary observations; they do not prove values throughout
hardware sleep or exhaust every platform latency mechanism.

On November 15, temporarily setting the parameter to N changed the early-resume
masks to PMC0 `0x8` and PMC1 `0x0`. The platform's Ethernet-specific ignore
remained, but blanket ignoring was disabled. S0i2.2 still accumulated zero.
Snapshots confirmed N during the test; cleanup and a subsequent live read
confirmed restoration to Y.

**Interpretation:** blanket ignoring alone does not explain the symptom.
No test combined RD3C=2 with this parameter set to N.

## 5. Wi-Fi/Bluetooth-disabled sleep

The user reported disabling both radios for the November 15 sleep between
approximately 19:34 and 19:39, then re-enabling them after wake.

- Monitor interval: 303 seconds.
- Hardware sleep: 298.294026 seconds.
- Monitor system-residency delta: 298.290472 seconds.
- Subsequent PMC read: S0i2.2 cumulative counters still zero on both PMCs.

There was no dedicated pre/post substate or radio-state capture for this test.
The later unblocked `rfkill` state is consistent with the user's reported
re-enablement, but does not independently verify the sleep-time radio state.
Software disabling is not proof of complete device power removal.

## 6. Remaining work and working assumptions

At the user's request, subsequent reasoning assumes expansion cards, external
devices, Wi-Fi, and Bluetooth are functioning correctly. This is a **working
assumption**, not a measured exclusion of every device or combination.

The agreed next diagnostic direction is a clean live Linux session using its
default configuration, comparing residency while accounting for USB boot-media
effects. No live-session sleep comparison has been completed here.

- S0i2.2 in a clean session would implicate differences in the installed software
  stack/configuration, subject to hardware and kernel differences.
- Continued absence would leave firmware/platform behavior, shared Linux
  behavior, and other internal-device dependencies unresolved.
- A Windows comparison or known-good identical board could establish whether
  this board/BIOS combination reaches S0i2.2 elsewhere. Neither has been tested.
- No alternate BIOS or SSD test, complete expansion-card removal comparison,
  or direct supply-power measurement has been performed in this follow-up.

## Source references

- [Linux v7.2.15 PMC core: enabled-mode iteration, latch control, LTR decoding](https://github.com/gregkh/linux/blob/v7.2.15/drivers/platform/x86/intel/pmc/core.c).
- [Linux v7.2.15 Meteor Lake PMC maps](https://github.com/gregkh/linux/blob/v7.2.15/drivers/platform/x86/intel/pmc/mtl.c).
- [Intel-authored latch-mode description](https://github.com/torvalds/linux/commit/8074a79fad2e34fce11ea2b2c515b984fc6b2a08).
- [Related Laptop 12 runtime-SSDT technique](https://github.com/Ronmi/fw12-s0ix-debug/blob/master/module/fw12_rtd3_fix.c) (different board/path; mutable external source).
