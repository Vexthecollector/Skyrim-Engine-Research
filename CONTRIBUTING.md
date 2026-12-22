# Contributing research

Start with a question about Skyrim itself. State what another author could learn without installing the mod that led to the investigation. A compatibility workaround, a hook address or a passing plugin test alone is insufficient. Include mods as experimental conditions and label the behaviour they introduce.

Open an issue for a question, conflicting trace or independent reproduction. For a new investigation, submit a Markdown report under `Engine/<topic>/` and link it from the README and function index.

## Report template

1. **Question and result.** What did the player see? What did the test establish?
2. **Environment.** Identify the executable version, platform, relevant plugins and settings.
3. **Method.** Include a minimal reproduction, a control and the measurements that distinguish competing explanations.
4. **Evidence.** Give the event sequence, relevant values and short sanitized trace excerpts. Separate observations from inferences.
5. **Functions.** Distinguish Address Library IDs, entry points, call sites and return addresses. State which builds were checked.
6. **Limits.** Record counterexamples, inconclusive tests and the next useful experiment.

Use your own descriptions and pseudocode. Link to upstream code. Leave out game binaries, memory dumps, saves, credentials, personal paths and unrelated logs.
