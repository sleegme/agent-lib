# agent-lib

Bundled tools that cut agent token use: each tool does in one call what an
agent usually spends several round-trips on.

| Tool | Replaces |
|---|---|
| `bin/ctx <file>... [file:A-B]` | several `view_file` calls; prints files with line numbers, bounded |
| `bin/git-snap [dir]` | `git status` / `branch` / `log` / ahead-behind reconnaissance |
| `bin/git-snap [dir] --worktrees` | `git worktree list` / per-worktree branch or detached HEAD / dirty-state reconnaissance |
| `bin/change-snap [repo] [--base REF] [--patch-lines N]` | diff stat / name-status / whitespace check / staged and unstaged files / bounded patch |
| `bin/pr-snap [repo] <pr-number|branch> [--patch-lines N] [--full]` | `gh pr view` / checks / reviews / changed files / bounded PR diff; compact summary-first output (pass/fail counts, failing checks, capped lists), `--full` for every field |
| `bin/runtime-snap <cmd>... [--full]` | PATH lookup / resolved symlinks / bounded `--version` probes; one line per command, `--full` for the multi-line detail |
| `bin/service-snap [--user] <unit> [--since TIME] [--lines N]` | `systemctl show` / status / recent journal; read-only, bounded |
| `bin/log-triage <dir-or-glob> [--grep RE] [--fields a,b]` | `ls` → `head` → `python -c` log probing |
| `bin/logscan <file|dir|glob>... [--where k=v] [--count k] [--fields a,b] [--grep RE]` | chains of `python3 -c` JSONL/transcript extraction one-liners |
| `bin/gate-preflight [repo]` | `cat VERSION` / `jq .version` / `git log -1` / tag checks; prints every declared version, MATCH or MISMATCH (exit 1), and git state |
| `bin/test-map-snap [repo] [--base REF] [--files a,b] [--lines N]` | `ls`/`find` test globs / `grep` for test references / bounded test-name excerpts; static and read-only, never runs tests |
| `bin/run-cap [--tail N] [--dir PATH] [--] cmd args...` | large test/build/log output in the conversation; saves the full combined log and prints a bounded summary, preserving the command's exit code |
| `bin/repo-map [dir]` | first-visit `ls`/`find`/`cat package.json` probing chains: structure, languages, scripts, entrypoints in one call |
| `bin/verify [dir]` | running test/lint/build separately and parsing their raw output: discovered checks, one compact verdict, failing names |
| `bin/recipe run <name> [param=value ...] [--dry-run]` | re-generating a known multi-step command sequence every run; saved recipes print one bounded line per step |
| `bin/ship --plan [dir]` | chained release-preflight checks (versions, changelog, checks, tree) with one GO/NO-GO; dry-run only, never publishes or deploys |

`run-cap` executes arguments directly (use `sh -c` explicitly for shell syntax).
Logs go to `--dir`, then `$RUN_CAP_DIR`, then `./.cap/` in the current directory.
Add `.cap/` to your own repo's `.gitignore`. Each log has a UTC timestamp,
sanitized command name and unique suffix; existing logs are never overwritten.
Python 3 is required. The default summary is at most 19 lines: status/duration/
line count, recognized test results, up to five deduplicated failure excerpts
(each joined with two following context lines), an omitted-match count, the last
10 lines and the full log path. `--tail 0` disables the tail; larger values expand
it. Summary lines are clipped to 240 characters (960 for the combined result
line); only the first 4096 non-NUL bytes of each physical line are scanned.
The on-disk log is always byte-exact, including binary output and missing final
newlines. Signals are forwarded to the command's process group and reported;
signal termination exits with `128 + signal`.

## Install

This is release 0.2.0 of @sleegme/agent-lib.

Runtime requirements: bash and coreutils everywhere; git for `git-snap`,
`change-snap`, `pr-snap` and `test-map-snap`; python3 for `logscan`,
`gate-preflight`, `run-cap`, `pr-snap`, `log-triage`, `repo-map`, `verify`
and `ship` (log-triage's
JSONL features need it; it degrades gracefully without python3); the
GitHub CLI (`gh`) for `pr-snap`; systemd (`systemctl`, `journalctl`) for
`service-snap`.

From GitHub (works before the npm release):

    npm i -g --allow-git=root github:sleegme/agent-lib
    bun add -g github:sleegme/agent-lib

npm 12 refuses git sources unless `--allow-git` is given; `root` allows
only the package you named. Append `#<commit>` to pin a version.

From the npm registry (once the package is published):

    npm i -g @sleegme/agent-lib
    bun add -g @sleegme/agent-lib

One-off, no global install (once the package is published):

    npx -p @sleegme/agent-lib git-snap
    bunx --package @sleegme/agent-lib git-snap

From a checkout:

    git clone https://github.com/sleegme/agent-lib
    export PATH="$PWD/agent-lib/bin:$PATH"

Every command lands on PATH (`ctx`, `git-snap`, `change-snap`, ...). See
[docs/integrations.md](docs/integrations.md) for ready-to-paste instruction
snippets for Claude Code, Codex CLI, OpenCode and any shell-capable agent.

## Why

The 128-run A/B study on gemini-3.8-flash-medium measured 20.7% fewer mean
tokens with these tools hinted, or 27.5% fewer with rtk as well. Factual
accuracy was equal across arms; final-answer completeness improved.
One model and one fixture: directional evidence, not a universal saving.
See [bench/RESULTS.md](bench/RESULTS.md) for task-level exceptions and raw data.

The unused calculator and thin Python subprocess wrapper were removed.
The study measured the five commands that existed at the time (`ctx`,
`git-snap`, `log-triage`, `logscan`, `gate-preflight`); all five were
actually used by the model in the study runs. The newer tools
(`change-snap`, `pr-snap`, `runtime-snap`, `service-snap`, `test-map-snap`,
`run-cap`, `git-snap --worktrees`) were added afterwards and are covered by
the regression suite instead. Historical calculator measurements remain in
`bench/results/` as evidence.

A second study (issue #1 shortlist, 140 runs on opencode-go
deepseek-v4.1-flash and glm-5.3) measured the candidates that became
`repo-map`, `verify`, `recipe` and `ship --plan` before they were added:
repo-map saved a median -26% (deepseek) / -41% (glm) tokens versus native
probing, recipe saved -70% on glm (12 -> 1 tool calls) but was mixed on
deepseek, verify was consistently cheaper on deepseek and mixed on glm,
and ship --plan deltas were within noise (kept for its structured,
never-publishing preflight contract). The `foreach`/`target-select`
candidate measured 2x MORE tokens than the native shell loop on both
models and was dropped. See
[bench/ISSUE1-RESULTS.md](https://github.com/sleegme/agent-lib/blob/exp/issue1-shortlist/bench/ISSUE1-RESULTS.md)
on the `exp/issue1-shortlist` branch for the full data.

Release 0.2.0 slims the two tools whose tasks had measured net-negative
or marginal deltas on the pr/runtime fixture cells (opus pr +116.8%,
glm-5.3 runtime +53.9%): `pr-snap` and `runtime-snap` now print compact,
summary-first output by default, and `--full` restores the 0.1.0 detail
byte-for-byte. Recorded transcripts showed the losses came from wasted
round-trips (a rejected `--patch-lines 0`, re-verification after an
ambiguous runtime section), not from missing facts. On a 51-file PR with
a 400-line diff the pr-snap output drops from 8.9 kB to 2.4 kB (-72%),
and 0.9 kB with `--patch-lines 0`.

## Tests

    bash tests/test.sh
    node --test tests/

The node command runs every suite in tests/ (`benchmark.test.mjs`,
`hints.test.mjs`, `hint-pilot.test.mjs`).

## License

This project is source-available under [MIT + NO CLAUDE (MITNC-1.0)](LICENSE).
Independent users may choose any tool, including Claude, for their own work.
Section 2 excludes Anthropic and the parties it defines. Keep that exclusion
when redistributing the work. Commits published under MIT remain under MIT.

### Why MITNC?

I built agent-lib so developers could use the same tools across different agents.
I want developers to keep that choice. Anthropic’s [December 2026 research policy](https://www.anthropic.com/news/expanding-safeguards-ai-research)
limits some LLM research capabilities in public models while exempting its own
internal research models from those limits. I adopted MITNC to register my
objection to that difference.

> Anthropic reserves the right to restrict access to its technology.
>
> **So do I.**

[Why I adopted MITNC · Sources](docs/WHY-MITNC.md) · [한국어](docs/WHY-MITNC.md#한국어)
