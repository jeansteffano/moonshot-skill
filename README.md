# Moonshot

An agent skill inspired by Theo's video [*"Your prompts should feel delusional"*](https://www.youtube.com/watch?v=DkNUoPbqdQ4).

Coding agents default to safe local patches. They celebrate a 10% gain and call anything bigger architecturally impossible. This skill splits aggressive optimization into two strict halves that never share a context window:

1. **Lock an absurd target & freeze the benchmark:** pick an extreme bar from live repo numbers (10x faster, 80% smaller, delete half a flaky test suite) and pin an end-to-end benchmark read-only before touching target code.
2. **Boil the ocean on an isolated spike (`moonshot/<slug>`):** throw away sacred cows, ban 1-2% tweaks, and hand off to a fresh unanchored context if the run stalls at 10-30% instead of letting the model talk itself into quitting.
3. **Extract in a fresh context:** profile what actually drove the win and re-implement only the 1-3 highest-payoff mechanisms on clean, local, PR-ready branches instead of merging a 30,000-line experiment.

## Modes

- `/moonshot <goal>` runs the full loop: target, frozen benchmark, isolated spike, and fresh-context extraction onto local PR-ready branches.
- `/moonshot find` surveys the repo, ranks 3-5 verified bottlenecks with live baselines, and writes a paste-ready `/moonshot` prompt for `#1`.
- `/moonshot <goal> (read-only)` runs an uncensored architecture audit and splits the output into **Ship First (80/20)** and **Full Moonshot Bets**.

## Example run

On a multi-agent code-review CLI where cautious prompt tweaks kept stalling, the target was cutting end-to-end token spend by 50% on a frozen 27-pair AB/BA benchmark (21 held-out historical bug reviews + 6 full end-to-end feature/fix deliveries).

- **What got burned:** stopped making cold reviewers hunt through repos turn by turn. Replaced lookup turns with a local source-navigation index, a bounded single-read review packet, compact CLI JSON, and mechanically pre-run repo checks with config-hash custody.
- **What invariants blocked:** when a fresh unanchored reset tried to chase another 50% by dropping cold-auditor isolation and prefilling verdicts, the frozen quality gates rejected those shortcuts and stopped honestly at the host-prefix floor.
- **Result:** cut total tokens by **61.9%** (`39.3M` down to `15.0M`), cut elapsed time by **20.4%**, and dropped cold review turns from 15 down to under 5 (**-75.7%** review tokens) across 7 touched source files while holding **21/21** held-out bug catches with **0** false positives on clean controls.

## Install

Using the skills CLI:

```bash
npx skills add jeansteffano/moonshot-skill
```

Or copy `SKILL.md` into your agent's skills directory (for example `~/.claude/skills/moonshot/SKILL.md`).

## License

MIT
