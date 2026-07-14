# Filter Character Language

*How to talk about a filter's resonance character — a shared vocabulary for design,
implementation, documentation, and control across the ElectroJam Effects line.*

This is the **character layer**: a small set of universal techniques that shape the
*personality* of a filter's resonant peak, plus a vocabulary that maps plain-English
requests ("more squelchy", "creamy warm peak", "add some growl") directly onto those
techniques. It sits on top of whatever **base topology** you start from (Moog ladder,
diode ladder, SVF, MS-20, Sallen-Key…). For the topologies themselves and how to model
them, see [`modeling-guide.md`](./modeling-guide.md).

> **One-line mental model:** *base topology sets the native flavor; the character layer
> seasons the resonant peak.* Everything below is the seasoning.

---

## 1. Core techniques (universal building blocks)

These apply to **any** base topology. Each is an independent axis you can turn up or down,
and they compose.

| Technique | What it controls | Effect on the resonant peak | Implementation notes |
|---|---|---|---|
| **Nonlinearity in resonance feedback** | Shape & hardness of clipping/saturation in the feedback path | Soft → creamy / musical · Hard (diode-like) → gritty / screaming / squelchy | `tanh(k·x)`, diode models, or multi-stage clipping. Param: hardness `k` or curve type |
| **Resonance drive / input gain** | How hard the signal (or feedback) is pushed into the nonlinearity | Increases grit, harmonics, aggression at the peak | Separate **Drive** / **Peak Drive** param. Can be level-dependent |
| **Asymmetry** | Different behavior on positive vs. negative cycles | Adds bite, brittleness, organic unevenness | Different `k` or a DC offset for the `+` and `−` sides |
| **Grit / character width** | Bandwidth around the resonant frequency that receives distortion | Narrow → pure / whistly peak · Wide → grungy / formant-like band | Parallel distorted band-pass path, or modulated `Q` on the nonlinearity |
| **Level-dependency** | Resonance behavior changes with input amplitude | Creates "fighting", growl, dynamic character | Sidechain/envelope detector modulates feedback gain or nonlinearity strength |
| **Modulated noise / drift** | Subtle instability or organic variation | Warble, liveliness, "bad component" feel | Low-level noise or slow random walk on cutoff / resonance / nonlinearity params |
| **Hysteresis / memory** | State-dependent behavior in the nonlinearity | Makes peaks feel unstable or "sticky" | Small state variable inside the waveshaper |

**Rule of thumb for cost:** on constrained targets, a **single well-chosen nonlinearity in
the feedback path** already delivers most of the character. Layer the rest only as needed.

---

## 2. Vocabulary → technique mapping

The canonical table. When a user says a word, this is what to reach for.

| Word / phrase | Sonic meaning | Primary techniques | "More of it" recipe |
|---|---|---|---|
| **Squelchy / squelch** | Bouncy, liquid, biting acid peak | Moderate-hard nonlinearity + resonance drive | ↑ diode-like hardness + moderate drive |
| **Acidic** | Edgy, slightly distorted bite | Hard nonlinearity + slight asymmetry | ↑ hardness + add asymmetry |
| **Screaming / screamy** | Piercing, aggressive, raw peak | Very hard nonlinearity + high drive + asymmetry | Max hardness + high drive + asymmetry |
| **Gritty / grungy / gnarly** | Textured, dirty, harmonically rich | Hard nonlinearity + drive + wider grit width | ↑ drive + widen grit width + optional modulated noise |
| **Growl / growling** | Chaotic beating between resonance and input | Level-dependency + overdriven self-osc + mild chaos | Add/enhance level-dependency + mild drift/noise |
| **Warble / warbly** | Highly chaotic/unstable version of growl | Hysteresis + modulated noise + drift | Strengthen hysteresis + more modulated noise |
| **Buzzy** | Saw-like / buzzy harmonics at the peak | Hard + asymmetric nonlinearity | ↑ asymmetry and hardness |
| **Brittle** | Sharp, easily breaking into growl | Asymmetric overdrive | ↑ asymmetry |
| **Creamy** | Warm, smooth, controlled peak | Soft nonlinearity + light smoothing | Soften hardness curve + reduce drive |
| **Liquid / liquidy** | Clean shape with natural amplitude variation | Softer nonlinearity + natural topology behavior | Soften feedback nonlinearity |
| **Whistly / whistling** | Pure, prominent, sine-like or edged peak | High `Q` + clean-moderate nonlinearity + narrow width | ↑ effective `Q` + narrow grit width |
| **Biting / bitey** | Sharp, aggressive edge | Harder nonlinearity or brighter base topology | ↑ hardness or use a brighter base |
| **Fat / warm / rich** | Thick, pleasing low-end emphasis | Soft nonlinearity on a Moog-style ladder base | Moog ladder base + soft nonlinearity |

**Composability:** requests usually combine. *"Bright screaming peak with some instability"*
= brighter base (SVF/Sallen-Key) + max hardness + high drive + asymmetry + a touch of
modulated drift. Layer freely.

---

## 3. Reverse mapping (sound description → likely base + technique)

Use this when a user describes a *result* and you need to pick a starting point.

| The user describes… | Likely base topology | Character techniques |
|---|---|---|
| Fat / warm / creamy / liquid bass, slight thinning at high resonance | Moog-style transistor ladder | Soft nonlinearity |
| Clean / bright / musical / versatile, stable low end | SVF / Oberheim SEM | Little to none (keep it clean) |
| Squelchy / acidic / bubbly | Diode ladder (or strong diode-like nonlinearity) | Moderate-hard nonlinearity + drive |
| Screaming / gritty / drive-sensitive / "fighting" | MS-20-style nonlinear resonance path | Hard nonlinearity + high drive + asymmetry |
| Growl / warble / chaotic beating | (most bases) | Level-dependency + mild chaos layers |
| Whistly / pure ringing | (most bases) | High `Q` + clean-moderate nonlinearity + narrow grit width |
| Buzzy | (most bases) | Hard + asymmetric nonlinearity in feedback |

---

## 4. Implementation recipes (high-level DSP)

**Basic structure (any topology):**

```text
feedback = output * resonance_amount
shaped   = nonlinearity(feedback, hardness, drive, asymmetry)
if grit_width > 0:
    shaped = mix(shaped, bandpass_around_fc(shaped, grit_width), width_mix)
y0 = input - shaped
# ... continue with the filter's integrator/ladder stages
```

**Recipe — "more squelchy acid peak"**
- Base: diode ladder (or simulate the diode inter-stage coupling)
- Nonlinearity: moderate-hard diode-like curve
- Drive: medium
- Grit width: medium-narrow
- Optional: slight asymmetry

**Recipe — "creamy warm peak on a ladder base"**
- Base: Moog-style transistor ladder
- Nonlinearity: soft `tanh` (low `k`)
- Drive: low
- Grit width: narrow or off

**Recipe — "screaming, gritty peak on a bright base with some instability"**
- Base: SVF or Sallen-Key (bright)
- Nonlinearity: very hard, asymmetric
- Drive: high (and level-dependent)
- Grit width: wide
- Add: low-level modulated drift / noise for the instability

---

## 5. Suggested control-surface parameters

Expose the character layer as a small, named parameter set that maps 1:1 to the vocabulary.
A good default surface:

| Parameter | Range | Vocabulary it moves |
|---|---|---|
| **Base** (topology select) | ladder / diode / SVF / MS-20 / Sallen-Key | fat ↔ clean ↔ acidic ↔ screaming |
| **Peak Drive** | 0 → hot | grit, aggression, squelch, scream |
| **Hardness** (nonlinearity curve) | soft `tanh` → hard/diode | creamy ↔ gritty ↔ screaming |
| **Asymmetry** | 0 → strong | bite, buzz, brittleness |
| **Grit Width** | narrow → wide | whistly ↔ grungy / formant-like |
| **Drift / Instability** | off → strong | warble, growl, "bad component" life |

Whatever the internal DSP does, the parameter *names and behavior* should read cleanly in
these terms so that documentation, presets, marketing, and support all speak one language.

---

## 6. Rules for consistent use

1. **Base topology sets the foundation.** Decide the native flavor (fat ladder vs. clean SVF
   vs. acidic diode) *before* applying character techniques.
2. **Natural-language requests map through §2** (and §3 for the reverse direction).
3. **Techniques are composable.** Layer freely — hard nonlinearity + level-dependency +
   modulated noise is a valid stack.
4. **"More / less" = raise / lower the relevant parameter** from the recipe columns.
5. **Hybrids are encouraged.** e.g. SVF base + diode-style nonlinear feedback + MS-20 drive
   sensitivity = a bright screaming peak that stays low-end-stable.
6. **Document in the same vocabulary** everywhere — user manuals, marketing, preset and patch
   descriptions — so the words stay stable across the whole product surface.
7. **On embedded targets (STM32), prefer the cheap path:** a single nonlinearity in the
   feedback path is often enough, and character modulation can run at control rate.

---

*Companion documents: [`modeling-guide.md`](./modeling-guide.md) (base topologies & DSP
methods) · [`agent-system-prompt.md`](./agent-system-prompt.md) (portable agent prompt) ·
the visual [`../filter-field-guide.html`](../filter-field-guide.html) (topology, sound &
community vocabulary reference).*
