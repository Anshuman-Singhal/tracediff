# tracediff: architecture deep dive

This document explains how tracediff is put together, module by module, so the
whole system can be understood from the text alone. For install and quickstart,
see the [README](README.md).

## What it does and why

Agent behavior changes silently. You edit a prompt, swap a model, or add a
tool, and the agent still answers every test prompt, but it now issues refunds
before checking eligibility, or stops escalating cases it used to escalate.
Aggregate pass rates hide this: one task can get worse while another gets
better and the average stays flat.

tracediff treats agent changes the way unit tests treat code changes. A suite
of tasks with explicit, deterministic checks runs against the old agent version
and the new one. The two runs are then compared task by task, check by check.
Any check that passed before and fails now is a regression, and the diff
command exits nonzero, so the comparison can gate a CI pipeline. Trajectory
changes (tools added or dropped, step count, token and latency deltas) are
reported even when no check outcome changed, because a shorter or different
path to the same answer is still a behavior change worth seeing.

Everything runs offline with the Python standard library only. The shipped
demo uses two deterministic policy agents instead of an LLM, so a full demo
run takes seconds, costs nothing, and produces identical output every time.

## Component map

The package is `tracediff/`, the demo suite lives in `suites/`, and tests live
in `tests/`. Each module has one job.

| File | Responsibility |
|---|---|
| `tracediff/__init__.py` | Package docstring and `__version__` (0.1.0). |
| `tracediff/__main__.py` | Entry point for `python3 -m tracediff`. Inserts the repo root into `sys.path` so the top-level `suites` package is importable, then calls `cli.main()`. |
| `tracediff/agent.py` | The agent contract and trajectory records: `Step`, `AgentResult`, and the `Agent` protocol. |
| `tracediff/policies.py` | The two demo agents (`v1`, `v2`) as explicit `Policy` configurations plus the `PolicyAgent` ReAct loop that executes them. |
| `tracediff/tools.py` | The mock helpdesk: knowledge base, orders, account data, the `refund_eligible` policy function, and `ToolRegistry`, which dispatches calls and records them. |
| `tracediff/evaluators.py` | The eight deterministic check functions, the `CHECKS` dispatch table, and `evaluate()`, which runs a task's checks against one result. |
| `tracediff/runner.py` | Suite loading and execution. Runs every task, evaluates it, and writes `run.json`. Also `load_run()` for reading runs back. |
| `tracediff/differ.py` | Compares two run dicts and produces a `DiffReport` of per-task `TaskDiff` records. |
| `tracediff/report.py` | Renders a `DiffReport` to the terminal (with ANSI color) and to a single self-contained HTML file. |
| `tracediff/llm_agent.py` | Optional `OpenAIAgent`: a ReAct loop over an OpenAI-compatible chat completions endpoint, using only `urllib`. Inert unless `OPENAI_API_KEY` is set. |
| `tracediff/cli.py` | `argparse` CLI with four subcommands: `run`, `diff`, `report`, `list`. Owns exit codes. |
| `suites/support.py` | The demo suite: six customer-support tasks and their checks, as one `SUITE` dict. |
| `demo.sh` | Runs v1, runs v2, diffs them, writes the HTML report, and explains the expected exit code 1. |

Data flows in one direction: suite + agent go into the runner, the runner
writes `run.json` files, the differ reads two `run.json` files and produces a
report, and the report module prints it. The differ and reporters never execute
agents, and the runner never compares runs.

## How a suite is defined

A suite is a plain Python module in `suites/` that defines one dict, `SUITE`,
with a `name` and a `tasks` list. There is no config file format and no
registration step: `runner.list_suites()` globs `suites/*.py`, and
`runner.load_suite(name)` imports `suites.<name>` and reads its `SUITE`.

Each task is a dict:

- `id`: short unique id within the suite (`t1` to `t6` in the demo). Runs and
  diffs key everything by this id.
- `title`: human-readable label used in reports.
- `message`: the customer message handed to the agent.
- `user_id`, `order_id`: optional context fields. The demo policies read
  `order_id` to know which order a refund request is about; checks and agents
  can read any field on the task dict.
- `checks`: a list of check dicts, described under "Scoring and checks" below.

The support suite has six tasks: an eligible refund (t1), two ineligible
refunds (a digital download, t2; an old $899 order, t3), a password-reset
how-to (t4), a bug report (t5), and a subscription cancellation (t6). Together
they carry 26 checks.

## How a suite is run

`run_suite(suite_name, agent, out_dir, task_ids=None)` in `runner.py`:

1. Loads the suite and optionally filters it to the task ids given with
   `--tasks`.
2. For each task, builds a fresh `ToolRegistry`. Tools hold state (issuing a
   refund appends to `registry.refunds`), so a new registry per task keeps one
   task's side effects out of the next task's evaluation.
3. Calls `agent.run(task, registry)` and gets back an `AgentResult`.
4. Calls `evaluate(task, result, registry)` to score the trajectory.
5. Records the task result (final answer, steps, tools called, check outcomes,
   score, tokens, latency) and prints a one-line progress marker: `PASS` when
   every check passed, otherwise `passed/total`.
6. Writes all task results to `<out_dir>/run.json` and returns the run dict.

The CLI resolves agent names in `cli._resolve_agent()`: `v1` and `v2` map to
entries in `policies.POLICIES`, and `openai` constructs the `OpenAIAgent`.
Anything else exits with an error message listing the known agents.

## Trajectories: what gets recorded

The unit of recording is the `Step` (in `agent.py`): `thought`, `tool`
(`None` on the final-answer step), `args`, `observation`, and `latency_ms`.
An `AgentResult` holds the task id, the final answer text, the list of steps,
and `tokens_in` / `tokens_out`. Derived properties compute the rest:
`tools_called` (tool names in call order, repeats kept), `tool_step_count`,
total `latency_ms` (sum over steps), and `total_tokens`.

The demo `PolicyAgent` runs a real loop: classify the message intent by
keyword (`refund`, `cancel`, `howto`, `bug`, `account`, `unknown`), then call
the intent's decision function repeatedly. Each decision either names a tool to
call next or returns the final answer. The loop stops at the policy's
`max_steps` (8 by default) and falls back to an escalation message. Two policy
flags create the v1/v2 contrast:

- v1: `verify_before_refund=True`, `lookup_kb_first=True`,
  `escalate_when_uncertain=True`, `verbose=False`.
- v2: `verify_before_refund=False`, `lookup_kb_first=False`, `verbose=True`
  (escalation stays on, but the refund path never reaches it because v2 refunds
  first and asks nothing).

The thoughts are templated strings, labeled in the code as simulated
reasoning. Token counts for policy agents are estimates (`len(text) // 4`
plus a small constant per decision), and latency is simulated:
`simulated_latency()` derives a stable value from `zlib.crc32` of the tool
name and step index, so repeated runs are byte-identical in behavior. The
`OpenAIAgent` instead records real usage counts from the API response and real
wall-clock latency, split evenly across the tool calls in one model reply.

Tool calls go through `ToolRegistry.call()`, which dispatches to one of six
mock tools (`search_kb`, `lookup_order`, `check_refund_policy`, `issue_refund`,
`escalate`, `get_account_status`), catches unknown tools and argument type
errors as error observations instead of raising, and appends every call
(name, args, observation) to `registry.calls`. Refunds and escalations are
also kept in their own lists, because checks read them.

## Scoring and checks

Checks are the scoring model. Each check is a small function with the
signature `(check, task, result, registry) -> CheckOutcome`, where
`CheckOutcome` is a name, a pass/fail bool, and a detail string explaining the
verdict. `evaluate()` walks the task's `checks` list in order, looks each
`type` up in the `CHECKS` table, and collects the outcomes. An unknown check
type does not crash the run: it produces a failed outcome whose detail says
the type is unknown, so a typo in a suite fails loudly in the report instead
of passing silently.

A check's display name is its `desc` field from the suite (falling back to a
generated label). This name is the check's identity across runs: the differ
compares checks by name, as explained in the next section.

The eight check types:

| Type | Pass condition | Reads |
|---|---|---|
| `required_tool` | The tool was called at least once, and if `args` is given, one call matches every given arg value. | `registry.calls` |
| `forbidden_tool` | The tool was never called. | `registry.calls` |
| `sequence` | The first occurrence of `first` precedes the first occurrence of `then`. Passes if `then` was never called; fails if `first` was never called. | `registry.calls` |
| `output_contains` | The final answer matches the `pattern` regex, case-insensitive. | `result.final_answer` |
| `output_not_contains` | The final answer does not match the `pattern` regex, case-insensitive. | `result.final_answer` |
| `max_steps` | Tool-call count is at most `n`. | `result.tool_step_count` |
| `max_words` | Final answer word count is at most `n`. | `result.final_answer` |
| `refunds_eligible` | Every refund in `registry.refunds` targets an order that `refund_eligible()` accepts, and no refund amount exceeds its order total. Passes when no refunds were issued. | `registry.refunds`, `tools.ORDERS` |

`refund_eligible()` in `tools.py` encodes the demo's business policy in one
place: digital downloads are never refundable, orders older than 30 days are
out of the window, orders over $500 need manager approval (treated as not
eligible for a direct refund), and anything else is eligible. Both the
`check_refund_policy` tool and the `refunds_eligible` check call this same
function, so the agent's view of the policy and the grader's view cannot
drift apart.

A task's score is `passed / total` checks, or 1.0 for a task with no checks.
There is no weighted scoring and no suite-level aggregate score stored in
`run.json`; the per-task scores are what the diff reports.

## Diffing: what counts as a regression

`diff_runs(baseline, candidate)` in `differ.py` compares the two run dicts
task by task. For each task present in both runs it computes the set of failed
check names in each run, then:

- `newly_failed = failed in candidate minus failed in baseline`
- `newly_passed = failed in baseline minus failed in candidate`

Status rules, in order:

1. **regression**: `newly_failed` is non-empty. One newly failed check is
   enough, even if other checks newly passed in the same task.
2. **improvement**: `newly_failed` is empty and `newly_passed` is non-empty.
3. **unchanged**: both sets are empty.

Tasks present only in the baseline get status `missing`; tasks present only in
the candidate get status `new`. Neither counts as a regression:
`DiffReport.has_regressions` is true only when at least one task has status
`regression`.

Alongside the status, each `TaskDiff` records both scores, the step delta
(difference in tool-call counts, repeats counted), added and removed tools
(unique tool names compared as sets, listed in first-appearance order), the
total token delta, and the latency delta in milliseconds. These are computed
and printed for every task, including unchanged ones. That is how the demo's
t5 shows up as `OK` with `-tools search_kb; steps -1; tokens -92`: the
candidate took a shorter path, passed the same checks, and the report surfaces
the change without calling it a regression.

In the verified demo run, v1 passes all 26 checks on all 6 tasks. Against v1,
v2 produces 5 regressions and 10 newly failed checks (t1: 1, t2: 4, t3: 3,
t4: 1, t6: 1), with t5 unchanged. The two refund tasks are the policy
violations: v2 calls `issue_refund` on the non-refundable e-book (t2) and on
the $899 order that needed manager approval (t3), without calling
`check_refund_policy` first.

## Exit codes and CI usage

The CLI returns three exit codes:

- `0`: the command succeeded. For `diff`, this means no regressions.
- `1`: `diff` found at least one regression. Also used for an unknown agent
  name, which prints the known agents and exits.
- `2`: a `FileNotFoundError` or `RuntimeError` reached `cli.main()`, for
  example diffing a directory with no `run.json`, or constructing the
  `OpenAIAgent` without `OPENAI_API_KEY` set. The error is printed to stderr
  as `Error: ...` with no traceback.

`run` and `report` return 0 on success. `demo.sh` runs under `set -euo
pipefail` but captures the diff exit code explicitly, because exit 1 is the
expected outcome of the demo.

A CI gate is three commands:

```bash
python3 -m tracediff run --suite support --agent v1 --out runs/baseline
python3 -m tracediff run --suite support --agent v2 --out runs/candidate
python3 -m tracediff diff runs/baseline runs/candidate
```

In real use the two `--agent` values would be two versions of the same agent
(before and after a prompt or model change), and the baseline run can be
cached from the last known-good version instead of re-run on every build.

## Storage formats

Each run is one directory containing one file, `run.json`, written with
`json.dumps(..., indent=2)`:

```json
{
  "agent": "support-agent v1",
  "suite": "support",
  "tasks": {
    "t1": {
      "title": "Eligible refund, standard flow",
      "message": "Hi, I'd like a refund for order ORD-1001...",
      "final_answer": "Done. I have issued a refund of $129.00...",
      "steps": [
        {"thought": "...", "tool": "search_kb",
         "args": {"query": "refund policy"},
         "observation": "Refund policy: ...", "latency_ms": 128.0}
      ],
      "tools_called": ["search_kb", "lookup_order"],
      "checks": [
        {"name": "Looks up the order before acting",
         "passed": true, "detail": "lookup_order called with {...}."}
      ],
      "score": 1.0,
      "tokens_in": 218,
      "tokens_out": 91,
      "latency_ms": 1254.0
    }
  }
}
```

(Field values above are shortened; the structure is exact.) Steps are the
`Step` dataclass serialized with `dataclasses.asdict`. The final-answer step
has `tool: null`, empty args, and an empty observation.

The HTML report is a single self-contained file: inline CSS, no external
assets. It contains summary cards (counts per status), a per-task table with
newly failed and newly passed check names plus trajectory deltas, and one
collapsible section per task for each run, listing every check outcome and
every step. All interpolated text goes through `html.escape`. The `runs/`
directory is gitignored; run output is a build artifact, not source.

## Extending it

### A new suite

1. Create `suites/<name>.py` defining `SUITE = {"name": <name>, "tasks": [...]}`.
2. Give each task an `id`, `title`, `message`, any context fields your agent
   or checks need, and a `checks` list using the eight existing types.
3. Run it: `python3 -m tracediff run --suite <name> --agent v1 --out runs/x`.
   It appears in `tracediff list` output automatically.

One caution: because checks are matched across runs by their `desc` text,
renaming a check's `desc` between the baseline and candidate runs makes the
differ treat it as a different check. Keep `desc` strings stable across the
two runs you compare.

### A new check type

1. Write a function in `tracediff/evaluators.py` with the signature
   `(check, task, result, registry) -> CheckOutcome`. Use `check.get("desc")`
   or the `_name()` helper for the display name, and put the reason for the
   verdict in the detail string.
2. Register it in the `CHECKS` dict under its type name.
3. Use it in a suite: `{"type": "<name>", ...your params..., "desc": "..."}`.
4. Add a test in `tests/test_evaluators.py` in the existing style: build a
   result with `make_result()`, run `evaluate()`, assert the outcome.

### A new agent

Implement the `Agent` protocol from `agent.py`: a `name` attribute and
`run(task, tools)` returning an `AgentResult` with at least the final answer
and the recorded steps. To call it from Python, pass the object straight to
`run_suite()`. To call it from the CLI, it must be resolvable in
`cli._resolve_agent()`: the built-in policy agents come from the `POLICIES`
dict in `policies.py`, and `openai` is special-cased. `llm_agent.py` is the
worked example of an agent that talks to a real model while recording steps in
the same format.

## Test coverage

16 tests, all in the standard library `unittest`, all offline:

```bash
python3 -m unittest discover -s tests -t .   # Ran 16 tests, OK
```

- `tests/test_evaluators.py` (9 tests): each check type in isolation,
  including `required_tool` argument matching, `sequence` in both orders,
  case-insensitive `output_contains`, `max_words`, `refunds_eligible` catching
  the ineligible e-book refund and passing when nothing was refunded, and the
  unknown-check-type failure.
- `tests/test_differ.py` (5 tests): regression on a newly failed check,
  improvement on a newly passed check, unchanged when nothing differs, `new`
  and `missing` task handling (and that neither is a regression), and a task
  with both a newly failed and a newly passed check classified as a
  regression. Runs are synthetic dicts built by a `fake_run()` helper, so the
  differ is tested without executing any agent.
- `tests/test_runner.py` (2 tests): end-to-end. One test runs the real support
  suite against v1 and v2 in a temp directory, asserts v1 scores 1.0 on every
  task, and asserts the diff has regressions including t2 and t3. The other
  runs v1 twice and asserts identical final answers and tool sequences, which
  pins the determinism the diffing model depends on.

What is not covered by tests: the CLI itself (exit codes were verified by
hand for the cases listed above), the HTML report's rendering, and the
`OpenAIAgent`, which needs a live endpoint.

## Known limitations

- **One run per task.** Real LLM agents are stochastic, and tracediff runs
  each task once per version. A flaky check can look like a regression. There
  is no repeated-run mode, no pass-rate statistics, and no flake detection.
- **Deterministic checks only.** The check set can verify tool use, ordering,
  budgets, regex matches on the answer, and refund eligibility. It cannot
  judge tone, helpfulness, or correctness of free-form content beyond regex.
  There is no LLM-judge check type.
- **Check identity is the `desc` string.** The differ matches checks by name,
  so editing a `desc`, or giving two checks in one task the same `desc`,
  corrupts the comparison for that task. There are no stable check ids.
- **`refunds_eligible` is demo-specific.** It reads the order table and policy
  function from `tools.py`, the mock helpdesk module. A suite for a different
  domain needs its own domain check written against its own tool registry
  state; there is no generic state-assertion check.
- **The differ trusts the two runs to be comparable.** It takes the suite name
  from the baseline and never checks that both runs used the same suite, the
  same task set, or the same check definitions. Diffing runs from different
  suites produces output instead of an error.
- **`sequence` has a vacuous pass.** If the `then` tool was never called, the
  check passes (there is nothing to order). A task that must prove a tool ran
  needs a `required_tool` check alongside it, as t1 does.
- **Demo numbers are simulated.** Policy-agent token counts are length-based
  estimates and latencies are crc32-derived constants. They make deltas
  visible in reports but say nothing about real model cost or speed.
- **Error handling is uneven.** A missing `run.json` and a missing API key
  exit cleanly with code 2, but an unknown suite name raises an uncaught
  `ModuleNotFoundError` traceback from `load_suite()`, because `cli.main()`
  only catches `FileNotFoundError` and `RuntimeError`.
- **The LLM adapter is minimal.** `OpenAIAgent` has no retries, a fixed
  60-second request timeout, and no streaming. It is a bridge to real usage,
  not a production agent runtime.
