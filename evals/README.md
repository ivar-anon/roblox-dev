# Benchmark: Claude with and without roblox-dev

Run with [`claude plugin eval`](https://code.claude.com/docs/en/plugin-evals),
which runs every case with the plugin and again with no plugin, and reports
the difference (Δ).

```bash
claude plugin eval . --allow-tools Write Edit --judge-model sonnet --no-publish
```

Each case is a prompt a Roblox developer would actually type. None of them
mention exploits, NaN, leaks or data loss: the graders check whether Claude
handles those on its own. `skill-fired` graders only report whether the
plugin's skill was used; they don't count toward the score.

Cases added for round 2: `data-schema-change`, `aim-direction-sync`, `streamed-tagged-parts`.

Results of the published runs are in [RESULTS.md](RESULTS.md).
