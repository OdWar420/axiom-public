# AXIOM OS

**A from-scratch, capability-secured, single-address-space operating system for RISC-V 64 — built milestone
by milestone, with empirical proof at every step.**

> Status: research prototype / proof-of-concept. It boots, exercises all four architectural pillars
> end-to-end, drops into an interactive capability shell, and halts. Not a production OS (no general
> userland, filesystem, or networking yet).

---

## What it is

AXIOM is a tiny operating system — the same *kind* of thing as Linux or Windows — but homemade, minimal,
and built around a single idea: **security by unforgeable keys**.

On an ordinary computer, a compromised program inherits whatever authority it was running with, and can
wander far beyond its job. AXIOM works like a building where every door needs a **keycard**: each piece of
code holds a card that opens exactly one region, with exactly the rights it was granted. It cannot forge a
card it was never handed, cannot copy a card to open more, and the front desk can cancel any card
instantly. Nothing a program does can exceed its card.

It runs on emulated RISC-V 64 hardware (QEMU), boots through real firmware into supervisor mode, brings up
four CPU cores, runs a sequence of live demonstrations and self-tests, and then powers off.

## The core idea — capability security

All authority in AXIOM is named only by **capabilities**: unforgeable tokens that each name a resource and
carry the rights over it. Four properties make them more than pointers:

- **Unforgeable** — code outside the tiny trust root simply cannot construct one.
- **Attenuable, never amplifiable** — you can hand out a *weaker* key (smaller region, fewer rights), never
  a stronger one.
- **Revocable, transitively** — cancel a key and everything derived from it dies at once, instantly.
- **Sealable** — a key can be turned into an opaque token that can be carried and passed around but not used
  until unsealed by the right holder.

The payoff is **no ambient authority**: a program starts able to do *nothing*, and can touch only what it
was explicitly granted a key to. This structurally defuses whole bug classes — the "confused deputy," and
the blast radius of a single compromised component.

Two more choices make AXIOM unusual: a **single shared address space** (isolation comes from the keys, not
from a separate memory map per process), and a **tiny, partly machine-proven trust root** instead of a giant
all-critical kernel.

## See it work

The trustworthy evidence is the system running — not a claim in a README. These are real recordings.

![AXIOM booting in QEMU](media/axiom-boot-screenshot.png)

- 🎬 **Boot** — `media/axiom-boot.mp4`: power-on through firmware into AXIOM, all milestone demos, the
  interactive shell prompt, and the deliberate isolation-fault finale.
- 🎬 **Verification suite** — `media/axiom-tests.mp4` and `media/axiom-tests-live.mp4`: the proof harnesses
  running and passing.

In the interactive shell you can drive the capability system **by hand** — mint a key, narrow it to a
read-only sub-view, and watch the system *grant* the legal access and *deny* the illegal one in real time:
out-of-bounds, wrong-permission, a forged widening, and use-after-revoke are **all refused**, by the very
same trust root that runs the rest of the OS.

## What's built and verified

Every milestone below is delivered and **verified** — meaning the legal behaviour occurs **and** a
discriminating illegal behaviour is actively *denied* **and** no leak escapes, re-run for determinism.

| # | Capability delivered | Verified by |
|---|---|---|
| M1 | Capability trust root: unforgeable / attenuable / revocable / sealable keys | unit + property tests |
| M2 | Bootable RISC-V 64 kernel | boots in QEMU |
| M3 | Supervisor mode under real firmware, device-tree bring-up, virtual memory on | boot bracket |
| M4 | W^X memory: no page is ever both writable and executable | live read-back |
| M5 | User mode + capability-gated system calls | denial brackets |
| M6 | Capability delegation across the user/kernel boundary | live demo |
| M7 | Zero-copy capability IPC between two protection domains; attenuation **and** revocation survive the transfer | live choreography |
| M8 | Cooperative scheduler with a **hardware deadline watchdog** that kills a runaway task | watchdog bracket |
| M9 | 4-core SMP; a key proven valid on one core and dead on another | cross-core proof |
| M10 | Transactional object store: snapshot isolation, write-conflict detection, crash-consistency | store brackets + tests |
| M11 | Real disk I/O with **capability-bounded DMA**; durability across reboots | two-boot durability proof |
| M12 | **Machine-checked proofs** (Verus) of the trust root's core invariants | 9 verified, 0 errors |
| M13 | **WASM sandbox** (validator + interpreter); a gauntlet of malicious modules, all contained | gauntlet 7/7 + tests |
| M14 | **CHERI** hardware capabilities: bounds, attenuation, unforgeability enforced by the CPU itself | proven on a CHERI-RISC-V emulator |

The four pillars every milestone maps to:

1. **Capability kernel & memory** — the trust root, W^X, user mode, system calls, IPC.
2. **Concurrency & scheduling** — cooperative scheduler, multi-core SMP.
3. **Unified I/O & semantic storage** — transactional object store, real disk I/O.
4. **Bootstrapping, language & verification** — boot, formal proofs, sandboxing, hardware capabilities.

## How it's proven — evidence before assertions

The project's discipline is **proof, never assertion**, across three layers:

- **Host tests (68)** encode the invariants over random operation sequences (no amplification, transitive
  revocation, seal/unseal round-trips, and more).
- **Bracketed live harnesses** — every kernel-level claim must show the positive *and* fire a discriminating
  negative *and* leave no escape token, re-run for determinism. Each guard is **mutation-tested**: remove it
  and the outcome must change — proving the check is load-bearing, not decorative.
- **Formal & hardware** — Verus machine-checks the trust root's invariants (and a deliberately broken
  version is rejected, proving the verifier discriminates); CHERI re-proves the same properties *in the
  instruction set*, moving them from "proved about our software" to "enforced by the machine."

The recurring anti-pattern the project hunts at every milestone is **decorative security**: a check that is
present but doesn't actually decide the outcome.

## By the numbers

| | |
|---|---|
| Image size | ~230 KiB |
| RAM footprint | < 1 MiB |
| Trust root | safe-only, zero external dependencies |
| Source | ~7,500 lines, 4 crates |
| Host tests | 68 (+ machine-checked proofs) |
| Target | RISC-V 64 (RV64GC), QEMU `virt`, supervisor mode |
| Cores | up to 4 (SMP) |

## Status & honesty

AXIOM is a **working proof-of-concept**, not a product. It demonstrates all four pillars end-to-end and lets
you drive the capability system interactively — then halts. Deliberately **not** done yet: a general-purpose
userland, loadable programs, a filesystem you can browse, networking, and the full hardware-capability
kernel port (the CHERI mechanism is proven; the complete port is future work, blocked on toolchain support).
Where something is unproven or unfinished, it is marked as such.

## FAQ

**Is this a real, usable OS?** It's a working proof-of-concept that exercises all four pillars end-to-end,
plus an interactive capability shell. It is not production-ready.

**Can it run on my PC directly?** No — your PC is x86; AXIOM is RISC-V, a different CPU. It runs inside QEMU
(which emulates a RISC-V machine), and in principle on real RISC-V hardware.

**How small is it?** The whole OS is a ~230 KiB image using under 1 MiB of RAM — genuinely
microcontroller-tiny, while still needing a 64-bit core with supervisor mode and an MMU.

**What is it good for?** The *design* it demonstrates is what real high-assurance systems use: sandboxing
untrusted code, secure roots-of-trust / service processors, safety-critical embedded, and hardware-enforced
memory safety (cf. seL4, CHERI/Morello, Oxide Hubris, CHERIoT). AXIOM is a from-scratch demonstration of
that whole stack.

**Why can't videos/screenshots fully "prove" it?** They can't — any rendered media is just pixels. The
honest evidence is running it yourself or replaying a real recorded session. That bar — *evidence before
assertions* — is the whole project.

## Source

The source code is **not public**. This repository is a public writeup and evidence archive; the
implementation is kept private.

---

*Describes AXIOM as of v0.14-dev. It reflects what is built and verified, not aspiration; where something is
unproven or unfinished it is marked as such.*
