# Filter Modeling Guide

*Base filter topologies and the ways to model them digitally (or in hybrid analog/digital),
plus nonlinearity/diode modeling, component-imperfection simulation, and the fidelity-vs-
efficiency trade-offs for desktop (DPF VST3/CLAP) vs. embedded (STM32) targets.*

This is the **modeling layer**. Pair it with the [`character-language.md`](./character-language.md)
**character layer**, which seasons the resonant peak of whatever base you build here.

> **Workflow:** pick a **base topology** → pick a **modeling/discretization method** at the
> fidelity your target can afford → add the **character layer** on top → expose parameters
> in the shared [vocabulary](./character-language.md#5-suggested-control-surface-parameters).

---

## 1. Base topologies & how to model each

**Quick native-character reference** (before any character-layer seasoning). Community
descriptors hold up remarkably consistently once you account for the base:

| Base | Native descriptors | High-resonance behavior |
|---|---|---|
| Moog transistor ladder (24 dB) | fat, warm, rich, liquid, dark, creamy, chewy | thins bass slightly; self-osc to sine (sometimes with a volume drop); can growl/undulate |
| SVF / Oberheim SEM / OTA (12 dB, multi-mode) | clean, bright, focused, versatile, musical, polite, crystalline, punchy; buzzy resonance | more controlled/musical peak; holds low end; can go nasal/buzzy; needs added nonlinearity for raw grit |
| Diode ladder (TB-303 / EMS) | squelchy, acidic, bubbly, chirpy/twirping, grittier | aggressive earlier; the defining "squelch" |
| MS-20 (Sallen-Key / OTA nonlinear path) | screaming, gritty, aggressive, biting, harsh, gnarly, fighting, drive-sensitive | warm/squelchy → screaming/harsh as drive rises; series LP→HP "fights" the input |
| ARP (4072 / 2600) | brighter, more cutting than a classic Moog ladder | strong, characterful resonance |
| CEM / Curtis / Sequential Prophet | musical, creamy resonance; greasy/groovy when driven | clean-musical; chip behavior adds character under drive |
| Sallen-Key / Steiner-Parker (+ "Brute Factor" feedback) | versatile; clean → big, unruly, wonky, ballsy with feedback | can self-osc unruly; keeps low end (opposite polarity vs. Moog) |
| Clean biquad | precise, clinical, consistent; little inherent character | pure/sterile until nonlinearity is added |

Details per topology follow.

### Moog-style transistor ladder (4-pole LP)
- **Structure:** cascade of 4 transistor stages + global resonance feedback.
- **Native character:** fat, warm, round, creamy; the classic bass-thinning as resonance rises.
- **Modeling options (simple → accurate):**
  - *Simplified:* 4 cascaded 1-pole stages + a single nonlinearity (at input or in feedback).
  - *Accurate:* trapezoidal integration of the full system of equations.
  - *Advanced:* Topology-Preserving Transform (TPT) / Zero-Delay Feedback (Zavalishin, Pirkle).
  - *Nonlinear stages:* model transistor behavior per rung, or a single global nonlinearity.

### Diode ladder (TB-303 / EMS style)
- **Structure:** similar cascade, but **diodes** instead of transistors → stronger inter-stage
  coupling, so poles move differently and the resonance is sharper/dirtier.
- **Native character:** squelchy, acidic, biting, liquid.
- **Modeling options:**
  - *Simplified:* cascaded stages + one main nonlinearity + a high-pass in the resonance
    feedback (the Open303-style approach).
  - *Accurate:* solve the coupled system (harder than the transistor ladder).
  - *Advanced:* TPT / Zero-Delay Feedback extensions for diode ladders.
  - *References:* Will Pirkle **AN-6**, Csound `diodeladder`, various VA diode-ladder projects.

### State-variable filter (SVF / Oberheim SEM style)
- **Structure:** two integrators + a summer + resonance feedback; simultaneous LP/HP/BP/Notch.
- **Native character:** clean, bright, musical, versatile, stable low end; morphable modes.
- **Modeling options:** **very efficient with TPT**, easy to keep stable — the default choice
  for a clean, cheap, multi-mode digital base.

### MS-20 style (Sallen-Key or OTA with a nonlinear resonance path)
- **Key feature:** dedicated **nonlinear elements (diodes/LEDs) in the resonance feedback
  path**; input gain/drive strongly shapes character; a series LP + HP config produces the
  "fighting" resonance.
- **Native character:** raw, screaming, aggressive, drive-sensitive.
- **Modeling:** put an explicit nonlinearity in the feedback (`tanh`, diode model, or richer);
  make it level-dependent for the fight/growl.
- **Worked example (ThreeTom MS-22):** a dual **LP (12 dB) → HP (6 dB) in series** (after the
  later OTA MS-20) with **explicit CV control over input gain** — from warm through
  asymmetrical saturation — and a resonance that pushes further into "screamy" territory. The
  series LP→HP interaction gives a "duophonic fighting resonance." A good template for exposing
  **Peak Drive** as a first-class, CV-able parameter.

### Other topologies to support
- **ARP (4072 / 2600)** — brighter, more cutting than a classic Moog ladder; a distinctive
  resonant voice worth offering as a "bright ladder" alternative.
- **CEM / Curtis / Sequential Prophet** — musical, creamy resonance that can turn
  "greasy/groovy" with certain chip behaviors when driven; the archetypal 80s-poly base.
- **Sallen-Key (Steiner-Parker style)** — often with a feedback / "Brute Factor" path; clean →
  big / unruly / ballsy with feedback, and it keeps low end at high resonance.
- **Multiple-feedback (MFB)**.
- **OTA-based** filters (Curtis/SSM-flavored).
- **Clean biquad** — a neutral baseline to which character techniques are added.

---

## 2. General modeling methods (choose per fidelity/cost)

| Method | Best for | Notes |
|---|---|---|
| **Trapezoidal integration** (± zero-delay feedback) | Accurate analog matching | The workhorse for VA integrators |
| **Topology-Preserving Transform (TPT)** | SVF, ladders; efficient + stable | Zavalishin/Pirkle; preserves analog structure, self-oscillates cleanly |
| **Wave Digital Filters (WDF)** | Modular nonlinear circuit modeling | Strong for explicit diode ports; highest structural fidelity |
| **Lookup tables + interpolation** | Cheap nonlinearities on embedded | Precompute I-V / reflected-wave curves |
| **Iterative solvers** (Newton-Raphson, Halley) | Implicit nonlinear systems | Per-sample or per-block; inside WDF/state-space |
| **Simplified cascade + global/per-stage nonlinearity** | Real-time / embedded | Most practical default; single feedback nonlinearity often enough |
| **Differentiable / neural approximations** | Research / learned models | Optional; when you want a data-driven fit |

---

## 3. Nonlinearity & diode modeling (simple → accurate)

> **Grit is deterministic distortion, not noise.** The character at the resonant peak comes
> from *harmonic generation* when the feedback signal is clipped, saturated, or
> asymmetrically shaped — not from added noise (though controlled noise/drift can enhance the
> "alive" feel). Input/drive **level** matters enormously, and the base **topology** shapes
> how the grit appears: coupled and squelchy on diode ladders, drive-sensitive and "fighting"
> on MS-20 paths, warm even when pushed on Moog ladders.

Multiple choices for the nonlinearity — especially the diode, which defines much of the
squelch/scream character.

1. **`tanh` approximation** — `y = tanh(k·x)`. Fastest. `k` sets hardness. Add asymmetry via
   offset or different `k` per side. *Good default.*
2. **Exponential / piecewise** approximations of the Shockley diode equation.
3. **Lambert W (or Wright Omega)** — explicit closed-form solutions for diode ports in WDFs;
   used in recent real-time WDF papers.
4. **Lookup tables (LUT) + interpolation** — precompute the diode I-V curve or reflected wave;
   very efficient on embedded platforms.
5. **Iterative solvers** (Newton/Halley) inside WDF or state-space models.
6. **Full Shockley equation** with temperature dependence — for advanced/aging simulation.

**"Bad / dying diode" simulation** (character & lo-fi realism):
- Modulate saturation current `Is` or ideality factor `n`.
- Add leakage (a parallel conductance).
- Add a small DC offset / threshold shift.
- Let those parameters **drift** slowly over time or with a simulated temperature.

---

## 4. Component imperfection & analog character

The "alive / vintage / broken-by-design" layer.

**Capacitor modeling:**
- Ideal integrator → add leakage (parallel high-value resistor) → subtle high-pass behavior.
- Voltage-dependent capacitance (esp. class-II ceramics).
- Aging: slow exponential decay or random walk on capacitance value.
- ESR (equivalent series resistance).
- Failure modes: dramatic leakage or value change.

**General analog imperfection techniques:**
- Slow random walk / Brownian motion on cutoff, resonance, or nonlinearity parameters.
- Per-stage slight **mismatch** (component tolerance).
- **Temperature** simulation affecting several parameters at once.
- **Hysteresis** in the nonlinear stages.
- Low-level **noise injection** (white or 1/f), modulated by resonance amount or drive.
- **Multiple parallel instances** with slightly detuned parameters, then mixed (ensemble
  "thickness" and organic beating).

---

## 5. Resonance-peak character layer

These are layered on top of any base above — the full treatment lives in
[`character-language.md`](./character-language.md). In brief:

- Nonlinearity shape/hardness in the resonance feedback path.
- Resonance drive (how hard the signal is pushed into the nonlinearity).
- Asymmetry in the nonlinearity.
- Grit / character width (how wide the distortion is around `fc`).
- Level-dependent resonance behavior.
- Modulated noise or drift tied to resonance.
- Hysteresis / memory in the feedback path.
- Controlled instability / mild chaos at extreme settings.

---

## 6. Fidelity vs. efficiency — choosing per target

| Target | Recommended default | Reach for higher fidelity when… |
|---|---|---|
| **STM32 / embedded** (real-time, tight CPU) | Simplified cascade or TPT + **one** feedback nonlinearity; run character modulation at **control rate**; LUT diodes | Only if a specific character demands it, and headroom allows |
| **Desktop plugin** (DPF VST3/CLAP, per the EJ line) | TPT with per-stage nonlinearity; oversample the nonlinear path | Shootout/hero presets → WDF, iterative solving, or Lambert-W diode ports |
| **Research / max fidelity** | WDF + full iterative solving; full Shockley + component imperfections | Always, budget permitting |

**Guiding rules**
1. Always consider the **base topology first** — it sets the native character.
2. Layer the **character techniques (§5)** on top.
3. For a requested sound, pick **both** a base modeling approach **and** the character techniques.
4. On embedded, prefer efficient methods unless higher accuracy is explicitly requested.
5. For maximum fidelity/research, WDF / iterative / Lambert-W are on the table.
6. Support **hybrids** — e.g. SVF base + diode-ladder-style nonlinear feedback + MS-20 drive
   sensitivity.
7. Always expose character parameters that map cleanly to the
   [vocabulary](./character-language.md#2-vocabulary--technique-mapping).

---

## 7. References & reference implementations

- **Vadim Zavalishin** — *The Art of VA Filter Design* (TPT / zero-delay feedback; the
  canonical text for SVF and ladder VA modeling).
- **Will Pirkle** — application notes incl. **AN-6** (diode ladder), and *Designing Audio
  Effect Plugins in C++* (VA filter chapters).
- **Open303** — open-source TB-303 model; the reference for the simplified diode-ladder +
  feedback high-pass approach and the acid character.
- **Csound `diodeladder`** opcode — another diode-ladder reference.
- **WDF + Lambert-W diode-port** literature (recent DAFx papers) — for explicit, real-time
  nonlinear circuit modeling.
- ElectroJam's own visual reference: [`../filter-field-guide.html`](../filter-field-guide.html)
  (topology character, community vocabulary, Eurorack module atlas, genre recipes).

---

*Companion documents: [`character-language.md`](./character-language.md) ·
[`agent-system-prompt.md`](./agent-system-prompt.md) · [`README.md`](./README.md).*
