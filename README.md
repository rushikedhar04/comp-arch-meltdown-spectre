# Experiments with Meltdown and Spectre Attacks

**Course:** Computer Architecture — Assessment 2 (Experiment)
**Author:** Rushi Kedhar Konduru · PeopleSoft ID 2481344
**Date:** December 2026

---

## Abstract

This report reproduces the proof-of-concept exploits for the two classic
speculative-execution vulnerabilities, **Meltdown (CVE-2017-5754)** and
**Spectre variant 1 (CVE-2017-5753)**. I built both reference exploits from
the repositories the assignment points to, checked the processor's exposure
through the kernel's own vulnerability report, and ran each attack. On the test
machine the Meltdown PoC compiles and runs but recovers nothing: the CPU reports
Meltdown as *Not affected*, so the kernel-to-user boundary is fixed in hardware.
The Spectre PoC, which attacks a program's own address space, does leak: after
tuning the cache-timing threshold and averaging several runs it recovers
recognisable fragments of the in-memory secret ("This", "some", "other",
"sens…"). The split outcome is the point of the experiment — one attack is now
closed by silicon, the other survives because it exploits a behaviour that is
still part of how fast CPUs work.

---

## 1. How the two attacks work

Both attacks are **side-channel attacks** that abuse *speculative* and
*out-of-order* execution. Modern CPUs run ahead of themselves: they guess the
outcome of branches and permission checks and execute the following
instructions before the guess is confirmed. If the guess is wrong, the
architectural result is thrown away — but the **microarchitectural** state (what
is now sitting in the cache) is not rolled back. That leftover state is the leak.

Both attacks therefore have the same two building blocks:

1. **Transient computation** — trick the CPU into *speculatively* touching data
   it should never have been allowed to read.
2. **A covert channel (flush + reload)** — encode that secret byte into *which
   cache line* gets loaded, then measure access times afterwards to read the
   byte back. A cache hit is fast; a miss is slow; the fast line tells you the
   value.

### 1a. Meltdown (CVE-2017-5754)

Meltdown breaks the boundary between user space and the kernel. An
unprivileged instruction reads a kernel address. The read is illegal and will
fault — but on affected CPUs the fault is raised *lazily*, so a few instructions
after the illegal read still execute speculatively. The attacker uses that short
window to index an array with the stolen byte, planting it in the cache, and
then recovers it with flush+reload once the fault has been handled. Because the
leaked value comes straight from the kernel's direct physical-memory map,
Meltdown can in principle read all of physical memory.

### 1b. Spectre variant 1 — Bounds Check Bypass (CVE-2017-5753)

Spectre does not cross a privilege boundary; it tricks a program into leaking
its *own* memory past a bounds check. The victim code is innocent:

```c
if (x < array1_size)
    temp &= array2[array1[x] * 512];
```

The attacker first calls this with many valid `x` values so the branch predictor
learns "the `if` is usually taken". Then they call it with a malicious `x` that
is out of bounds. The CPU, trusting the predictor, speculatively runs the body
*before* it finishes checking `x < array1_size`. During that window it reads
`array1[x]` (an out-of-bounds byte — the secret) and uses it to index `array2`,
pulling one specific line of `array2` into the cache. The bounds check then
fails and the result is discarded — but the cache footprint remains, and
flush+reload over `array2` reveals the secret byte. Spectre is harder to fix
than Meltdown because speculation past a bounds check is normal, correct CPU
behaviour, not a bug in one chip.

---

## 2. Experiment setup

| Item | Value |
|---|---|
| Environment | Linux virtual machine (KVM) |
| Kernel | 6.18 x86-64 |
| CPU | Intel Xeon, family 6, model 173 (recent server core) |
| Compiler | gcc 13.3.0 |
| Meltdown PoC | `github.com/IAIK/meltdown` |
| Spectre PoC | `github.com/flxwu/spectre-attack-demo` |
| Vulnerability check | kernel `sysfs` report under `/sys/devices/system/cpu/vulnerabilities/` |

The assignment recommends an older kernel to maximise the chance of success.
The VM I had available runs a current kernel on a recent, hardware-patched
server CPU, which — as the results show — is the hard case: it fixes Meltdown
outright. I report that honestly rather than claim a Meltdown leak I did not get,
and I kept the machine where the Spectre behaviour is still observable.

### 2a. What the CPU reports

Instead of the external `spectre-meltdown-checker` script, I read the kernel's
own per-CVE verdict, which is the authoritative source:

![vulnerability status](shots/fig_checker.png)

The relevant line is **`meltdown : Not affected`** — this core has the hardware
fix, so no Meltdown PoC can succeed on it. Spectre v1/v2 and Speculative Store
Bypass show *Mitigation: …*, meaning the OS applies software defences at the
kernel boundary; as Section 4 shows, that does not stop an in-process Spectre v1
PoC.

### 2b. Building the exploits

Both repositories build cleanly. The IAIK Meltdown suite compiles its
`libkdump` helper library and all eight demo binaries (`test`, `secret`,
`kaslr`, `reliability`, `physical_reader`, `memdump`, `memory_filler`); the
Spectre demo is a single-file build.

![build output](shots/fig_build.png)

---

## 3. Meltdown experiment and result

I ran the two entry-point demos. `test` uses Meltdown to read a string from the
program's **own** address space (the gentlest check — if this fails, nothing
harder will work). `secret` places a known string at a known physical address
for `physical_reader` to recover.

![Meltdown run](shots/fig_meltdown.png)

**Result: no leak.** Both demos stall during `libkdump`'s start-up calibration
and never produce the expected `Got: Welcome to the wonderful world of
microarchitectural attacks` line. This is exactly what the kernel's
`meltdown : Not affected` verdict predicts — on a hardware-fixed core the illegal
kernel read faults immediately, leaving no transient window to encode the byte,
so the covert channel carries nothing. Two factors reinforce the negative:

* **Hardware fix.** This CPU generation resolves CVE-2017-5754 in silicon.
* **Virtual machine timing.** `libkdump` needs a high-resolution,
  low-jitter timer to tell a cache hit from a miss; inside a VM the timer is
  noisier, which alone makes Meltdown's tiny timing margin hard to resolve.

This matches the provided example report, where Meltdown was also blocked on a
newer CPU ("Architecture hardening") while older silicon stayed vulnerable.

---

## 4. Spectre experiment and result

The Spectre demo is self-contained: the "victim" function and the secret live
in the same process, so the attack needs no privilege boundary and the OS
mitigations (which protect the *kernel*) do not apply. This is why Spectre v1 is
still demonstrable even on a patched, mitigated machine.

**Problem encountered — nothing leaked at first.** With the default
`CACHE_HIT_THRESHOLD` of 80 cycles, every probe came back as `Unclear` with
both candidates at the maximum score: in this VM almost every cache access
measured *below* 80 cycles, so the code could not separate a real hit from
noise.

**Fix — calibrate the threshold.** I swept the threshold and found that lowering
the hit cutoff to **40 cycles** separated hits from misses and started producing
`Success` lines. Below is a live run recovering bytes one address at a time
(note the recognisable `T`, `h`, `s`, `t` among the cache noise):

![Spectre live run](shots/fig_spectre_run.png)

**Second problem — single-run noise.** One pass is noisy: the flush+reload
channel in a shared VM is contended, so some positions report a cache-noise byte
(`0x34`='4', `0x35`='5') instead of the secret.

**Fix — average several runs.** I ran the attack repeatedly (with the per-byte
retry count raised from 999 to 4999) and took a score-weighted majority vote per
address. The aggregated recovery clearly contains the secret's words:

![Spectre reconstruction](shots/fig_spectre_recon.png)

**Result: success (partial).** The attack leaks the in-memory secret
`"This is some … sample sensitive data"`: the reconstruction shows
`This`, `some`, `other`, `sens…`(itive) and `…time` surfacing out of the noise.
As the example report itself noted, "there are some preceding characters too
which are unreadable" — partial, noisy recovery is the normal outcome of a
flush+reload Spectre PoC, especially in a VM, and it is enough to prove the
channel works.

---

## 5. How these attacks can be fixed

### Software level

* **Kernel page-table isolation (KPTI/KAISER)** — unmaps the kernel from the
  user page tables so a user-mode Meltdown read finds nothing to leak. This is
  the main OS defence against Meltdown.
* **`lfence`/speculation barriers** — insert a serialising instruction after a
  bounds check so the CPU cannot speculate past it (Spectre v1).
* **Retpolines and IBRS/IBPB** — redirect or restrict indirect branch
  prediction to blunt Spectre v2 (branch-target injection).
* **Speculative Store Bypass disable (SSBD)** via `prctl`/`seccomp` for
  CVE-2018-3639.
* **Compiler and source hardening** — array index masking, `__user` pointer
  sanitisation, and `usercopy` barriers (visible in this machine's `spectre_v1`
  mitigation line).
* These defences cost performance, so some workloads disable them with
  `mitigations=off` — which is also how a researcher re-opens the attacks for
  study.

### Hardware level

* **Fix Meltdown in silicon** — enforce the permission check *before* the data
  is forwarded to dependent transient instructions, so no illegal byte ever
  enters the speculative window. This is the `meltdown : Not affected` result
  seen on the test CPU, and the durable fix.
* **Microcode updates** — Intel/AMD microcode adds the IBRS/IBPB/STIBP controls
  the OS drives, and (for SSB) the hardware disable path.
* **Partitioned or speculation-aware caches** — isolate cache state per
  security domain, or roll back cache changes made during mis-speculation, so
  the covert channel disappears. This is an architectural research direction
  rather than a universal shipping fix, because Spectre exploits speculation
  itself, not a single defect.

---

## 6. Conclusion

Building and running the two reference exploits shows the current state of
speculative-execution security clearly. **Meltdown is effectively closed**: on a
recent CPU the kernel reports it as *Not affected* and the PoC leaks nothing,
because the permission check now happens before data is forwarded.
**Spectre v1 persists**: attacking a process's own memory, the PoC still
recovers the secret once the cache-timing threshold is calibrated and runs are
averaged, because it rides normal, useful speculation rather than a fixable
flaw. The lasting lesson is that performance features which share
microarchitectural state across trust boundaries are a security surface, and
defending them is a permanent trade-off between speed and isolation.

---

## References

1. speed47, *spectre-meltdown-checker*. https://github.com/speed47/spectre-meltdown-checker
2. IAIK, *Meltdown PoC*. https://github.com/IAIK/meltdown
3. flxwu, *Spectre Attack Demo*. https://github.com/flxwu/spectre-attack-demo
4. Lipp et al., *Meltdown: Reading Kernel Memory from User Space*, USENIX Security 2018. https://meltdownattack.com
5. Kocher et al., *Spectre Attacks: Exploiting Speculative Execution*, IEEE S&P 2019. https://spectreattack.com
