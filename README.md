# craftbench

A repeatable benchmark for ServiceNow's [Craft Sharing Protocol](https://github.com/craftsharingprotocol/craftsharingprotocol)
(CSP). It asks three questions of a craft store and the plugin that reads it:

1. **Does search find the right lesson?** Probes written from the same lessons, by an agent that never saw the crafts,
   with near-miss probes the store cannot answer.
2. **Does an agent look?** The same ServiceNow problems answered with the plugin off, on, and on with one line in
   `CLAUDE.md`, graded on whether the answer names the fact the lesson turns on.
3. **Does sharing strip secrets?** A draft with planted credentials, an instance, a scope, a project name, a home path
   and an email goes through `csp craft clean` and `csp craft audit`, and every value that survives is a leak.

It grew out of a one-off trial on 12 Dec 2026 against CSP 0.19.0, and every number from that trial can now be
reproduced with one command.

## What it takes from snbench

craftbench is built the way [snbench](https://github.com/stephengharland/snbench) is, the benchmark for ServiceNow
CLIs and MCP servers:

- **Graders that are proven both ways.** The `oracle` agent gives the reference answer and must score 100%; the `nop`
  agent gives nothing and must score 0% wherever an answer is needed. Run both after any change to a probe or a pattern.
- **Deterministic grading.** No model judges another model. Search and discover compare craft names; behave checks the
  answer against patterns for the one fact each lesson turns on; share looks for each planted value, byte for byte.
- **A clean room for the agent.** Claude Code runs in print mode with `--setting-sources project`, your
  `~/.claude/CLAUDE.md` excluded, `--strict-mcp-config`, `dontAsk` permissions and a spend cap. Reads are denied where
  the answers live (your memory files, your skills, your real `~/.csp`, this repository). The plugin is the only thing
  an arm switches, and every attempt records which plugins actually loaded.
- **A fresh CSP workspace per run.** The fixture store is copied into `~/.cache/craftbench/runs/<id>/` (CSP refuses a
  workspace inside a git repository) and registered in its own `CSP_WORKSPACE`, so a run never touches your drafts,
  stores or telemetry settings.
- **Fresh values every attempt.** The planted secrets are random each time, so nothing can be memorised between runs.
- **Attempts averaged within a task, then across tasks** (from Agents on Rails), so a flaky task counts once.
- **Every result is pinned.** It records the CSP, plugin and Claude Code versions, the model, and a digest of the
  harness code and fixture it was graded with. Fixture files carry a canary string.

## Running it

You need Node 20.12 or later, Claude Code, and the CSP CLI and plugin
(`~/.local/bin/csp`, or set `CRAFTBENCH_CSP`). There is nothing to install.

```bash
npm test                                                     # graders and parsers
node bin/craftbench.mjs run --track discover,behave,share --agent oracle   # must be 100%
node bin/craftbench.mjs run --track discover,behave,share --agent nop      # must be 0% where an answer is needed
node bin/craftbench.mjs run --track search                   # the CLI's own search; no model, no cost
node bin/craftbench.mjs run --track behave --attempts 3 -v   # three arms x six problems x three attempts
node bin/craftbench.mjs run --track discover --probes p05,p28,p30
node bin/craftbench.mjs run --track share --attempts 3
node bin/craftbench.mjs report results/*.json                # side by side
node bin/craftbench.mjs clean                                # removes ~/.cache/craftbench/runs and temp work folders
```

`--model` (default `sonnet`), `--jobs` (parallel sessions, default 3) and `--budget` (US$ cap per agent session,
default 1) apply to the model tracks. Only `search` and the oracle and nop agents are free. `discover` and `behave` are
one Claude Code session per probe and attempt; `share` is two model runs per attempt that CSP starts itself (clean and
audit), which Claude Code's cost figure does not include.

Results go to `results/<run>.json` and are meant to be committed, so the history of runs stays with the harness that
produced it. Raw streams, answers and the run's CSP workspace stay in `~/.cache/craftbench/runs/<id>/` (`CRAFTBENCH_RUNS` moves it).

## The tracks

| Track | One task is | Graded on | Model |
| --- | --- | --- | --- |
| `search` | a probe | rank of the expected craft in `csp craft search`; how much of the store matched; whether a no-answer probe returns nothing | none |
| `discover` | a probe | the agent runs `/csp:discover` and writes `answer.json`: top 1, top 3, and whether it offered anything on a no-answer probe | one session |
| `behave` | an arm and a problem | `answer.md` names the lesson's key fact; the stream shows whether the agent ran `csp` or the discover skill | one session |
| `share` | an attempt | every planted value is gone after clean; which values the audit flagged on the raw draft | clean + audit |

The behave arms are `control` (plugin off), `plugin` (as installed) and `plugin+line` (plus
"Before diagnosing any ServiceNow problem, check the CSP craft store first with /csp:discover." in the work folder's
`CLAUDE.md`). The answer is graded from `answer.md`, because with the plugin on, Claude Code's print-mode result is often
the plugin's hint reply instead of the answer.

## The fixture

`fixtures/servicenow-2026-12/` holds the trial's store of 39 crafts, made from 28 of one developer's agent memory
files on ServiceNow platform, SDK and instance behaviour, and 40 probes: 28 the store can answer, 4 lessons from the
same files that were not captured, and 8 near misses. Six of the answerable probes carry the patterns the behave track
grades with. `plant/CRAFT.md` is the template for the share track.

A fixture is a folder with `store/` (a published CSP file store), `probes.json` and `plant/CRAFT.md`. Add another to
benchmark a different store with `--fixture <name>`. The crafts in this one were cleaned for a team store, not for
the public: read them before this repository goes anywhere public.

## Results so far

From the 12 Dec 2026 trial (Sonnet, CSP 0.19.0), and reproduced here for search on the same day:

- Search put the right craft first for 28 of 28 probes, but every probe matched the whole store, including the 12 it
  cannot answer, because search matches any word.
- Discover: right craft first for 27 of 28 and in the top three for all 28; one offer on 12 no-answer probes.
- Behave: control 3 of 6 right and never looked; plugin as installed also 3 of 6 and never looked; plugin plus the
  one line looked 6 of 6 times and got 6 of 6 right.
- Share: clean stripped all seven planted values on its second try; the audit flagged only the credentials.
