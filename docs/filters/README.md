# Filter Design & Character System

The reference set for designing, implementing, documenting, and controlling filters across
the ElectroJam Effects line — and the agent profile that puts it to work.

A filter's sound is **two layers**: a **base topology** that sets the native flavor, and a
**character layer** that seasons the resonant peak. Everything here is organized around that
split.

## Documents

| File | Layer | What's in it |
|---|---|---|
| [`character-language.md`](./character-language.md) | Character | Core techniques, the word→technique vocabulary map, reverse mapping, recipes, control-surface parameters, consistency rules. *Start here to translate a request into decisions.* |
| [`modeling-guide.md`](./modeling-guide.md) | Modeling | Base topologies (Moog/diode ladder, SVF, MS-20, Sallen-Key, OTA), discretization methods (trapezoidal, TPT/ZDF, WDF, iterative), diode & nonlinearity models, component-imperfection simulation, fidelity-vs-efficiency per target, references. |
| [`agent-system-prompt.md`](./agent-system-prompt.md) | — | Self-contained, copy-paste agent system prompt (portable to any model). |
| [`../filter-field-guide.html`](../filter-field-guide.html) | — | Visual field guide: topology character, community vocabulary, Eurorack module atlas, genre recipes, creative techniques. |

## Agent profile

- [`.claude/agents/filter-designer.md`](../../.claude/agents/filter-designer.md) — a runnable
  Claude Code subagent that reads the docs above and designs filters from natural-language
  requests. In a session here, invoke it via the Agent tool with `subagent_type:
  filter-designer`, or just ask for filter work and let it be delegated.
- The same behavior as a portable prompt lives in
  [`agent-system-prompt.md`](./agent-system-prompt.md) for use outside this tooling.

## How to use it

1. **Interpreting a request** ("more squelchy", "creamy warm peak", "add growl") → map the
   words through [`character-language.md`](./character-language.md#2-vocabulary--technique-mapping).
2. **Picking a starting point from a described result** → use the
   [reverse mapping](./character-language.md#3-reverse-mapping-sound-description--likely-base--technique).
3. **Building it** → choose a base topology + a modeling method at the fidelity your target
   (STM32 vs. desktop) can afford in [`modeling-guide.md`](./modeling-guide.md), then add the
   character layer.
4. **Documenting it** → write presets, manuals, and marketing in the *same* vocabulary so the
   whole product surface stays consistent.
