# Contributing engine research

A report should teach a developer something about Skyrim that remains useful outside the mod that exposed it. Name the engine mechanism in the title. State the finding in the opening paragraph and in the README entry. Both should make sense to a reader unfamiliar with the test setup.

For example, “Multiplicative perk entries compound on the running magnitude” describes the mechanism. “The upgraded lab produced a stronger potion” belongs in the evidence.

## Report structure

1. **Engine behaviour** — Lead with the specific behaviour and the conditions under which it occurs. Use a descriptive title such as “Active effect persistence during actor unload”.
2. **Technical explanation** — Identify the relevant structures, functions and order of operations. Distinguish a function entry, call instruction, hook site and return address. Label reconstructed names and pseudocode.
3. **Implications for mod authors** — Explain what to measure, which assumptions can fail and how to distinguish similar symptoms.
4. **Supporting evidence** — Give the runtime, platform, relevant plugins and settings. Include a reproducible procedure, a control and the measurements. Identify anything introduced by a plugin. Separate gameplay observations, disassembly, simulations and inference.
5. **Limitations** — State where the finding may not apply. Include counterexamples and the next test that would resolve an open question.

## Review checklist

- Can another author use the finding without knowing the character, destination or mod list?
- Does the evidence support the scope of the claim? One observed callback order does not establish a universal timing guarantee.
- Does the report distinguish native behaviour from a workaround? A passing plugin test alone establishes only the tested implementation’s behaviour.
- Are the examples sanitized and the links, calculations and offsets checked?

Open an issue for a replication or conflicting observation. For a new report, submit a Markdown file under `Engine/<topic>/` and update the [research index](README.md) and [function index](Functions.md). Keep existing paths when revising a report so published links continue to work.

Use original descriptions and pseudocode. Link to upstream code. Omit binaries, saves, memory dumps, credentials, personal paths and unrelated logs.
