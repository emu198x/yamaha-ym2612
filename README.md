# yamaha-ym2612

The Yamaha YM2612 (OPN2) FM synthesis chip and its CMOS twin, the YM3438, as
a Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-yamaha-ym2612`](https://github.com/emu198x/yamaha-ym2612/tree/main/crates/emu198x-yamaha-ym2612) | [crates.io](https://crates.io/crates/emu198x-yamaha-ym2612) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Sega Mega Drive uses it, and so does the
YM2610 crate for the SNK Neo Geo. Play198x's VGM playback is a planned
consumer.

## What it models

The crate models the whole chip:

- **FM:** six channels of four-operator FM in all eight algorithms, with
  feedback, detune and multiple.
- **Envelopes:** key scaling and SSG-EG.
- **Global:** the LFO, both timers and their IRQ, and CSM key-on.
- **Channel 3:** per-operator frequencies.
- **DAC:** the DAC that can stand in for channel 6.
- **Bus:** the busy flag, the status read, the test registers and the TEST
  pin.

The chip runs a 24-slot pipeline with an internal clock every six input
clocks. The crate steps that pipeline one internal clock at a time, so
register writes land on the slot the silicon would land them on, and the
`mol` and `mor` output pins change when the silicon's do.

The crate follows Nuked-OPN2 1.0.12 by Nuke.YKT, at commit `335747d7`.
It re-expresses that model in Rust and does not bind to it. ymfm is the
second reference.

It covers two variants. `Variant::Ym2612` is the NMOS original, with its
9-bit DAC and the "ladder effect". `Variant::Ym3438` is the CMOS reissue,
with no ladder step. The source does not distinguish revisions within either
variant, and I have not checked whether any behaves differently.

## Using it

```rust
use emu198x_yamaha_ym2612::{Variant, Ym2612};

let mut chip = Ym2612::new(Variant::Ym2612);
chip.write(0, 0x28); // port 0: register address
chip.tick(); // one input clock: master clock / 7 on the Mega Drive
let samples = chip.take_samples(); // one [left, right] per 144 input clocks
```

The [API documentation](https://docs.rs/emu198x-yamaha-ym2612) is on docs.rs.

## How it is checked

Each row is a group of tests in
[`tests/`](https://github.com/emu198x/yamaha-ym2612/tree/main/crates/emu198x-yamaha-ym2612/tests)
or in
[`src/tests.rs`](https://github.com/emu198x/yamaha-ym2612/blob/main/crates/emu198x-yamaha-ym2612/src/tests.rs).
Nuked-OPN2 is an implementation, reverse-engineered from a die shot. It is
not a measurement of hardware.

| Area | Checked against |
|---|---|
| Algorithms, envelopes, SSG-EG, the LFO, channel 3 and CSM, timers and status, the DAC, detune and multiple, key-on edge cases, the test registers, on both variants | Nuked-OPN2 at commit `335747d7`: the MOL, MOR and IRQ pins clock for clock, and every value read |
| Clock and sample cadence, the ladder effect, the busy flag, timer A and IRQ, status ports, reset, snapshots and the TEST pin | Unit tests in `src/tests.rs` that name no outside source |

No test here compares the crate with a recording from a real chip.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Ayamaha-ym2612),
where this chip's issues carry the `chip:yamaha-ym2612` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **Everything the Nuked-OPN2 comparison cannot show.** The tests demand
  Nuked-OPN2's output. I have no recording from a real chip to check it
  against.
- **Which boards read status at every port.** The `status_on_all_ports` field
  records the source's answer: true on the YM3438, on Mega Drive boards with
  the chip inside an ASIC and on the TeraDrive, false on the first boards
  with a discrete YM2612. I have not checked that list against hardware.

## Not modelled

Nothing is recorded as deliberately left out.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the chip variant and the Mega Drive model or
board revision, include the register sequence, and say what real hardware
does and how you know: a datasheet page, a recording, or a test.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/yamaha-ym2612/blob/main/crates/emu198x-yamaha-ym2612/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
