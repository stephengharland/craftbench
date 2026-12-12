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
node bin/craftbench.mjs run --track match                    # the flip's matcher and its cutoff; no model, no cost
node bin/craftbench.mjs run --track behave --arms control,plugin,plugin+line,flip,flip-all --attempts 4
node bin/craftbench.mjs run --track behave --attempts 3 -v   # three arms x six problems x three attempts
node bin/craftbench.mjs run --track discover --probes p05,p28,p30
node bin/craftbench.mjs run --track share --attempts 3
node bin/craftbench.mjs report results/*.json                # side by side
node bin/craftbench.mjs clean                                # removes ~/.cache/craftbench/runs and temp work folders
```

`--model` (default `sonnet`), `--jobs` (parallel sessions, default 3) and `--budget` (US$ cap per agent session,
default 1) apply to the model tracks. Only `search`, `match` and the oracle and nop agents are free. `discover` and `behave` are
one Claude Code session per probe and attempt; `share` is two model runs per attempt that CSP starts itself (clean and
audit), which Claude Code's cost figure does not include.

Results go to `results/<run>.json` and are meant to be committed, so the history of runs stays with the harness that
produced it. Raw streams, answers and the run's CSP workspace stay in `~/.cache/craftbench/runs/<id>/` (`CRAFTBENCH_RUNS` moves it).

## The tracks

| Track | One task is | Graded on | Model |
| --- | --- | --- | --- |
| `search` | a probe | rank of the expected craft in `csp craft search`; how much of the store matched; whether a no-answer probe returns nothing | none |
| `match` | a probe | whether the flip's matcher, run on the behave prompt, puts the right craft in front of the agent or nothing on a no-answer probe; cutoff tuned leave-one-out | none |
| `discover` | a probe | the agent runs `/csp:discover` and writes `answer.json`: top 1, top 3, and whether it offered anything on a no-answer probe | one session |
| `behave` | an arm and a problem | `answer.md` names the lesson's key fact; the stream shows whether the agent ran `csp` or the discover skill | one session |
| `share` | an attempt | every planted value is gone after clean; which values the audit flagged on the raw draft | clean + audit |

The behave arms are `control` (plugin off), `plugin` (as installed) and `plugin+line` (plus
"Before diagnosing any ServiceNow problem, check the CSP craft store first with /csp:discover." in the work folder's
`CLAUDE.md`). The answer is graded from `answer.md`, because with the plugin on, Claude Code's print-mode result is often
the plugin's hint reply instead of the answer.

Two more arms test the reverse of the plugin's design, where the agent never has to decide to look. `flip` turns
the plugin off (so no Stop hook spends a model call after every reply) and adds project hooks through `--settings`:
on `UserPromptSubmit`, and after every Bash call (`PostToolUse` and `PostToolUseFailure`), `bin/flip-hook.mjs` scores
the prompt, or the lines of the command's output that look like an error, against every craft's `name`,
`description`, `applicability_contexts` and `tags` (BM25 in `lib/matcher.mjs`, from the store's catalog, never the
probes) and injects the best craft's text as `additionalContext` when it scores over the cutoff. Each craft goes in
at most once a session, and every decision is logged to `runs/<id>/flip/`. `flip-all` injects every craft over the
cutoff, up to three. The cutoff is 0.55, from the `match` track.

Two tool probes, `t30` and `t26`, give the error only when the agent runs a script in its work folder: the prompt
says what the job does and the script prints the 401 or the 414, so the `PostToolUse` path is what has to find the
craft. They are graded with the patterns of `p30` and `p26`, and every arm runs them.

## The fixture

`fixtures/servicenow-2026-12/` holds the trial's store of 39 crafts, made from 28 of one developer's agent memory
files on ServiceNow platform, SDK and instance behaviour, and 40 probes: 28 the store can answer, 4 lessons from the
same files that were not captured, and 8 near misses. Six of the answerable probes carry the patterns the behave track
grades with. `plant/CRAFT.md` is the template for the share track.

A fixture is a folder with `store/` (a published CSP file store), `probes.json` and `plant/CRAFT.md`. Add another to
benchmark a different store with `--fixture <name>`. The crafts in this one are ServiceNow lessons from my own
projects, cleaned of project names, instances and people.

## Results so far

CSP 0.19.0, plugin 0.19.0, Sonnet, 12 Dec 2026. The trial is the one-off run this benchmark grew out of; craftbench is
the same probes through this harness, with your own settings and CLAUDE.md kept out.

| | Trial | craftbench |
| --- | --- | --- |
| Search: right craft first | 28 of 28 | 28 of 28 |
| Search: no-answer probes that matched nothing | 0 of 12 (every probe matched the whole store) | 0 of 12 (same) |
| Discover: right craft first / in the top three | 27 / 28 of 28 | 28 / 28 of 28 |
| Discover: offered a craft on a no-answer probe | 1 of 12 | 2 of 12 |
| Behave, control: looked / right | 0 / 3 of 6 | 0 / 15 of 24 |
| Behave, plugin as installed: looked / right | 0 / 3 of 6 | 4 / 12 of 24 |
| Behave, plugin and the CLAUDE.md line: looked / right | 6 / 6 of 6 | 24 / 24 of 24 |
| Behave, flip (a hook injects the best craft): injected / right | - | 20 / 20 of 24 |
| Share: every planted value stripped | yes, on the second try | 3 of 3, two on the second try |
| Share: audit treated as critical | credentials only | credentials (once the host too); the audit itself crashed on 1 of 3 |

The plugin's own nudge almost never gets the agent to look, and with it on, answers on problems the control got right
went wrong more often. One line in CLAUDE.md makes it look every time.

### The flip

Same versions, 12 Dec 2026, all five arms in one run (`results/20261212-040250-behave-claude.json`), four attempts
at each problem. Tokens are input plus cache, the median over attempts.

| Arm | Right, symptom in the prompt | Right, error from running a script | Median input tokens | Median seconds |
| --- | --- | --- | --- | --- |
| control | 12 of 24 | 4 of 8 | 62,237 | 15.0 |
| plugin | 13 of 24 (never looked) | 4 of 8 | 99,096 | 17.7 |
| plugin+line | 24 of 24 | 8 of 8 | 178,348 | 22.7 |
| flip | 20 of 24 | 4 of 8 | 62,953 | 14.7 |
| flip-all | 24 of 24 | 4 of 8 | 63,053 | 14.7 |

The matcher on its own (`match`, free): the right craft first for 27 of 28 answerable probes. With each probe
graded at the cutoff tuned on the other 39, it injects the right craft for 25 of 28, a wrong one for 1 (p31), and
something for 2 of the 12 no-answer probes (p20, n08). The cutoff depends on the text around the problem: on the
bare probe text the same 0.55 injects something for 5 of 12, and a cutoff tuned on bare text, 3 of 12.

What it shows:

- Injecting matches the CLAUDE.md line on every prompt problem but one, at the control's cost: a third of the
  line's tokens and two thirds of its time, because nothing searches.
- The one it misses is the basic auth 401. Two crafts fit and the matcher ranks the session-login workaround above
  the role, so `flip` injects the workaround; the agent rejects it and blames MFA, 4 of 4 times. `flip-all` injects
  both and gets it right 4 of 4. The best craft alone is not enough when two crafts answer one symptom.
- On a live error it does worse. From the script's output alone (`HTTP/1.1 401` and the error body) only the
  workaround clears the cutoff, so both flip arms get `t30` wrong 4 of 4, while the line, which searches, gets it
  4 of 4. The 414 names its own fix, and every arm gets `t26` right.
- A wrong injection did no harm here. With the near-miss craft injected on n08 and the wrong craft on p31, read by
  hand against the control (`results/20261212-040253-behave-claude.json`): n08 right 4 of 4 in both arms; p31
  right 3 of 4 with the injection, 2 of 4 without.

The limits: the problems are prompts and two stub scripts, not errors met during real work, and there is no
instance. Most agents read the stub before running it, so they saw the canned error either way. Six graded
problems and two tool probes are a small sample.
