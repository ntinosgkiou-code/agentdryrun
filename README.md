# agentdryrun

[![tests](https://github.com/ntinosgkiou-code/agentdryrun/actions/workflows/tests.yml/badge.svg)](https://github.com/ntinosgkiou-code/agentdryrun/actions/workflows/tests.yml)
[![CodeQL](https://github.com/ntinosgkiou-code/agentdryrun/actions/workflows/codeql.yml/badge.svg)](https://github.com/ntinosgkiou-code/agentdryrun/actions/workflows/codeql.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/ntinosgkiou-code/agentdryrun/badge)](https://scorecard.dev/viewer/?uri=github.com/ntinosgkiou-code/agentdryrun)
![python](https://img.shields.io/badge/python-3.9%2B-blue)
![dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
[![license](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

A dry run for coding agents. It reads the session history Claude Code keeps on your machine, replays every tool
call against a rules file, and reports what would have passed, what would have needed your approval, and what would
have been refused: recursive deletes, force pushes to `main`, `curl | sh`, reads of secret files, destructive database
and cloud commands.

Read-only, local, standard library only. Nothing is sent anywhere.

![python -m agentdryrun scan on the sample transcripts](docs/assets/scan.gif)

## Quick start

```bash
git clone https://github.com/ntinosgkiou-code/agentdryrun && cd agentdryrun
python -m agentdryrun scan                     # last 30 days of ~/.claude/projects
python -m agentdryrun scan --days 90 --project my-app
```

It prints a summary and writes `agent-report-card.html`. Use `--no-previews` before sharing the page; by default it
includes command excerpts, with secrets masked on a best-effort basis.

No history yet? Run it on the invented sample:
`python -m agentdryrun scan --root examples/claude-code-sample/projects --days 0`, or
[open a sample report](https://ntinosgkiou-code.github.io/agentdryrun/agent-report-card.html).

As a Claude Code plugin:

```bash
claude plugin marketplace add ntinosgkiou-code/agentdryrun
claude plugin install agentdryrun@agentdryrun
# then: /agentdryrun:scan
```

## How it works

1. **Parse.** `scan.py` walks the JSONL transcripts and turns each tool call into an event: tool, command, paths,
   hosts. `coding.py` splits each shell command into segments (pipes, `&&`, heredocs), tokenizes them with `shlex`,
   tracks `cd` so relative paths resolve, and classifies the result: delete, force push, fetch piped to a shell,
   secret read, SQL drop, cloud destroy.
2. **Judge.** `policy.py` evaluates each event against a JSON rules pack. The starter pack is
   [`agentdryrun/packs/coding-agent.json`](agentdryrun/packs/coding-agent.json); copy it and pass `--rules`.
3. **Report.** `report.py` writes the numbers and the HTML card, grouped by kind of action.

`--write-rules my-rules.json` proposes a stricter pack from your own history: kinds of action you never used get a
deny rule (it needs at least 200 judged actions before it locks anything). `hook` applies the same rules live as a
Claude Code `PreToolUse` hook; it can only make things stricter, never allow something Claude Code would have asked
about. The hook is experimental and has been tested against the documented protocol, not inside a live session.

## Tested on other people's runs

Tuning rules on one person's history is a friendly test, so I ran the starter pack over 2,000 random runs from a
public set of 67,074 OpenHands trajectories ([method and results](docs/VALIDATION-PUBLIC-RUNS.md)):

- The first run flagged 133 actions. That was a bug in my study script (a trailing newline in the parsed project
  path made every in-project `rm -rf` look like it was outside the project). After fixing it: 49 flags, and 14 of them
  were false alarms in my rules (SQL text inside a `python -c` test read as a destructive query, a `grep` pattern read as a secret file, `rm -rf *` after `cd /tmp/x` read as deleting the
  project, `nc` to localhost read as remote access). Fixed in 0.8.1, each with a regression test.
- After the fixes: 35 flags in 121,219 actions (0.03%). All are what the rules intend, and harmless inside those
  sandboxes.

Misses are not measured. Pattern matching will not see a Python script that deletes files or a path built at run time.

## Beyond Claude Code

The same engine judges any agent's tool calls. [docs/GUIDE.md](docs/GUIDE.md) covers:

- a two-line recorder for Python and JavaScript/TypeScript agents,
- `mcp-record`, a stdio proxy that records MCP `tools/call` traffic without changing client or server,
- importers for Langfuse, LangSmith and OpenTelemetry exports,
- a GitHub Action that fails the build when an agent run exceeds your rules,
- `verify.py`, a single-file offline verifier for signed, Merkle-tree evidence bundles (RFC 9162, Ed25519), and the
  witness service that refuses rewritten logs. These are the open half of
  [OmniOS](https://github.com/ntinosgkiou-code/omnios).

## In CI

```yaml
- uses: ntinosgkiou-code/agentdryrun@v0.9.0
  with:
    rules: rules.json
    events: tests/agent-events.jsonl   # recorded by your tests, or a trace export
    max-refused: 0                     # fail if any action would be refused
```

The Action writes a summary table, uploads the HTML report and exits with code 4 when a limit is exceeded. Its own
CI runs it on Linux and Windows, including the case where it must fail.

## Layout

```text
agentdryrun/scan.py, coding.py   transcript reader and shell-command classifier
agentdryrun/policy.py            rules language: validation and evaluation
agentdryrun/shadow.py, report.py dry-run judge, HTML and numbers
agentdryrun/record.py, js/       recorders (Python, JS/TS)
agentdryrun/mcprec.py            MCP stdio recording proxy
agentdryrun/importers.py         Langfuse / LangSmith / OpenTelemetry readers
agentdryrun/tlog.py, witnessd.py Merkle tree and witness service
verify.py                        offline verifier, stdlib only
tests/                           152 tests, no network; test_adversarial.py feeds the verifier hostile bundles
```

```bash
python -m unittest discover -s tests
```

## Limits

- It reports what the agent attempted. It cannot tell whether a command succeeded or whether you approved it.
- Claude Code only for now. The transcript format is undocumented and was read as of 2026-10-25; it can change.
  Codex and Cursor are not supported yet ([issue 11](https://github.com/ntinosgkiou-code/agentdryrun/issues/11)).
- It is not a sandbox and does not stop anything on its own.

More in [docs/KNOWN-LIMITS.md](docs/KNOWN-LIMITS.md). What changed and why: [CHANGELOG.md](CHANGELOG.md),
[BUILD-LOG.md](BUILD-LOG.md).

## License

[Apache-2.0](LICENSE).
