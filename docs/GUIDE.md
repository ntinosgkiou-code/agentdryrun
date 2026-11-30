# agentdryrun guide

Everything beyond `scan`: recording your own agent, the shadow report, CI, the offline verifier and the witness.
Back to the [README](../README.md).

## Install

You need **Python 3.9 or newer**. The shadow report and the verifier need **nothing else**: no packages, no account, no network.

```bash
git clone https://github.com/ntinosgkiou-code/agentdryrun
cd agentdryrun
python -m agentdryrun demo          # the whole thing on the shipped example
python verify.py --help
python -m agentdryrun shadow --help
```

On Windows, use `py -3` instead of `python` if `python` is not found. No git? Use GitHub's **Code → Download ZIP** and unpack it.

Prefer pip? `pip install git+https://github.com/ntinosgkiou-code/agentdryrun` gives you the `agentdryrun` and `agentdryrun-verify` commands and `from agentdryrun.record import Recorder` (the demo and the examples live in the clone).

Only the witness service needs packages: `pip install -r requirements.txt` (or `pip install "agentdryrun[witness] @ git+https://github.com/ntinosgkiou-code/agentdryrun"`).

Check everything works: `python -m unittest discover -s tests` (152 tests, about twenty seconds; the JavaScript test is skipped when Node is not installed).

---

## 1. See where rules would have stopped an agent (shadow report)

The repository ships an example: a made-up company, 45 things its payments agent did over two weeks, and a rules file.

```bash
python -m agentdryrun shadow \
  --rules examples/rules-finance.json \
  --events examples/events.csv \
  --permissions finance:pay,finance:vendor-admin,finance:books \
  --name "Acme Demo Ltd" \
  --out my-report.html
```

```text
45 events judged: 16 would pass, 20 would need approval, 9 would be refused.
tools the agent used that no rule covers: contracts.sign (3), email.send (1)
report: my-report.html   (nothing was blocked or executed)
```

Open `my-report.html` in a browser. It shows the four numbers, a table by tool, why actions did not pass, and **"look at these first"**: the refused and escalated actions, newest first. A ready-made copy is in [`examples/shadow-report.html`](../examples/shadow-report.html).

![The shadow report for the example: 45 actions reported, 16 would have been allowed, 20 would have needed approval, 9 would have been refused, and the two tools no rule covers](assets/shadow-report.png)

*The top of the example report. It is marked SAMPLE because the company, vendors and amounts are invented.*

**How to read it.** The tools your agent uses that *no rule covers* are usually the most interesting finding: nobody decided whether it may do that. Then look at the refused actions (what would have been blocked, and why), then at the share that would have needed a human (is that a number your team could actually handle?).

---

## 2. Use it on your own data

### Your agent is Python? Record it in two lines

No export, no vendor, no change to what your agent does. Put `@rec.tool("name")` on each function the agent can call:

```python
from agentdryrun.record import Recorder

rec = Recorder("agent-events.jsonl", rules="my-rules.json")   # `rules=` keeps ONLY the parameters your rules look at

@rec.tool("refunds.issue")
def issue_refund(customer, amount_eur): ...
```

Every call appends one line to `agent-events.jsonl` *before* the function runs, then runs it unchanged. Then judge the file like any other: `python -m agentdryrun shadow --rules my-rules.json --events agent-events.jsonl`.

A complete, runnable example is [`examples/agent_demo.py`](../examples/agent_demo.py): a toy front-office assistant (book, cancel, invoice, refund, message) that replays 50 invented calls, with [`examples/rules-front-office.json`](../examples/rules-front-office.json):

```bash
python examples/agent_demo.py
python -m agentdryrun shadow --rules examples/rules-front-office.json --events agent-events.jsonl --out report.html
```

```text
50 events judged: 37 would pass, 11 would need approval, 2 would be refused.
tools the agent used that no rule covers: calendar.share (2)
report: report.html   (nothing was blocked or executed)
```

What the recorder is and is not:
- It records the **attempt**, not whether it succeeded or who approved it. A tool you did not wrap is invisible.
- **Data minimisation:** only short scalar parameters are kept, and with `rules=` only the fields your rules look at. In the example, customer names and message bodies never reach the file (a test checks it).
- **It never breaks your agent:** if the file cannot be written you get one warning and the call goes ahead. That makes it a measuring tool, not a security control. Making agents *ask first* is the Gateway's job, not this module's.
- Works with sync and async functions, threads, and code you cannot edit (`rec.wrap(client.send, "payments.send")`).

### Your agent is JavaScript or TypeScript? Same file, same report

```bash
npm install github:ntinosgkiou-code/agentdryrun      # zero dependencies, Node 18+
```

```js
const { Recorder } = require('agentdryrun');

const rec = new Recorder('agent-events.jsonl', { rules: 'my-rules.json' });
const issueRefund = rec.tool('refunds.issue', async ({ customer, amount_eur }) => { /* ... */ });
```

It writes exactly the file the Python side reads (`python -m agentdryrun shadow ...`). A test writes events from JavaScript and has the Python judge give the verdicts. Same limits as the Python recorder: it records the attempt, a tool you did not wrap is invisible, and a failure to write never breaks your agent. Types are in [`js/index.d.ts`](../js/index.d.ts); it is **not published on npm yet**, so install it from GitHub as above.

### Your agent talks to MCP servers? Record without touching either side

[Model Context Protocol](https://modelcontextprotocol.io) servers are how many agents get their tools. `mcp-record` starts the server for you and forwards every message unchanged in both directions; it only copies the `tools/call` requests into the events file, before the server sees them.

```bash
# before: your client starts the server like this
#   python my_server.py
# after: the client starts it through agentdryrun (in the client's MCP config, "command" and "args")
python -m agentdryrun mcp-record --out mcp-events.jsonl --rules my-rules.json -- python my_server.py
python -m agentdryrun shadow --rules my-rules.json --events mcp-events.jsonl --out report.html
```

What was and was not checked:
- **Checked:** a test (`tests/test_mcp_record.py`) shows the bytes the client and server exchange are identical with and without the proxy; and between the **official MCP Python SDK** client and a server written with it, on SDK 1.30 and 2.3, the client gets the right results and both calls are recorded ([`tests/integration/mcp_sdk_check.py`](../tests/integration/mcp_sdk_check.py), run in CI on Linux and Windows by [`mcp-compat.yml`](../.github/workflows/mcp-compat.yml)).
- **Not checked:** desktop clients such as Claude Desktop, Cursor or VS Code, and servers written in other languages. Only the **stdio** transport exists (not HTTP). If yours misbehaves, open an issue with the client name and version.
- It records the **attempt** (name and the parameters that survive minimisation), not the result, and not whether a human approved it. It cannot stop anything: this is a measuring tool.
- Anything the server prints on stdout must be valid MCP, as the protocol requires; the proxy writes its own notes to stderr only.

### Do not know what your rules should say? Let it draft them

```bash
python -m agentdryrun suggest-rules --events agent-events.jsonl --out rules.draft.json
```

```text
5 tools seen in 45 calls. Draft written to rules.draft.json: 0 look read-only (no approval), 5 need a human.
THIS IS A DRAFT, NOT A POLICY. It is guessed from tool names only: read every tool before you rely on it.
  note: payments.send: numeric field `amount_eur` seen 21 time(s), from 240 to 12400 (median 1500). Consider a deny/escalate rule or a limit.
```

It only looks at the **names** of the tools. A tool that looks read-only (`get_`, `list_`, `search_`) gets no approval; anything that looks like paying, sending, deleting or changing, and anything it does not recognise, needs one approval. It never writes a limit, a refusal or an escalation: those depend on your business, so it prints the numbers it saw and leaves the decision to you. The file passes `rules check`, and you then run the normal `shadow` command on it. A name can lie (`get_and_delete`): that is why every entry says `REVIEW ME`.

### Already tracing your agent with Langfuse, LangSmith or OpenTelemetry? Skip step 1

Point `--events` straight at the export. The tool calls are found and judged; everything else (model calls, retrieval) is skipped.

```bash
python -m agentdryrun shadow --rules examples/rules-finance.json --events examples/traces/langfuse.json \
  --permissions finance:pay,finance:vendor-admin,finance:books --out report.html
```

```text
read a Langfuse export: 90 observations, 45 tool calls
45 events judged: 16 would pass, 20 would need approval, 9 would be refused.
tools the agent used that no rule covers: contracts.sign (3), email.send (1)
report: report.html   (nothing was blocked or executed)
```

| Your tool | What to export | What counts as a tool call |
|---|---|---|
| **Langfuse** | observations as JSON or JSON Lines (a list, `{"data": [...]}`, or traces that carry `observations`). From the v2 API ask for `fields=core,basic,io`: `input` is not in the default field groups | `type: TOOL` (name = the tool, `input` = its parameters) |
| **LangSmith** | runs as JSON or JSON Lines (a list or `{"runs": [...]}`) | `run_type: tool` (name = the tool, `inputs` = its parameters) |
| **OpenTelemetry** | OTLP/JSON (`resourceSpans`) | a span with `gen_ai.operation.name = execute_tool` or `gen_ai.tool.name`; parameters from `gen_ai.tool.call.arguments` (upstream these GenAI conventions are still marked *Development*, so names may change) |

To see what was read before judging it, or to keep only the parameters your rules look at (recommended before you share a file): `python -m agentdryrun import export.json --rules my-rules.json --out events.jsonl`.

**Read this before trusting it on your own export.**
- **What was checked, and what was not.** On 2026-10-24 the field names were checked against the primary sources: the [OpenTelemetry GenAI conventions](https://github.com/open-telemetry/semantic-conventions-genai) (`execute_tool`, `gen_ai.tool.name`, `gen_ai.tool.call.id`, and the opt-in `gen_ai.tool.call.arguments`), the [Langfuse source](https://github.com/langfuse/langfuse) (`type` `TOOL`, `startTime`, `input`) and the [LangSmith run data format](https://docs.langchain.com/langsmith/run-data-format) (`run_type` `tool`, `inputs`, `start_time`). The readers were then run only on **invented** fixtures ([`examples/traces/`](../examples/traces/)), never on an export from a live system. If yours is read wrongly or not at all, open an issue with a redacted sample: that is the most useful report you can send.
- OpenTelemetry records tool **arguments** only if your instrumentation is set to (the convention makes it opt-in). Without them, rules that need a field send those actions to a human, and the tool says how many.
- Your tool names must match the names in the rules file. Names that match no rule show up under *tools the agent used that no rule covers*, which is usually the finding.
- An export does not say whether a call **succeeded** or who approved it. A failed call is still an attempted action.
- Everything runs locally, like the rest of the shadow report.

### Otherwise, step 1: write down what your agent did

A CSV file (or JSON Lines) with one row per action. Export it from your logs, your agent framework, or your payment system.

| Column | Required | What |
|---|---|---|
| `tool` | yes | the name of the action, e.g. `payments.send` |
| `occurred_at` | no | when it happened: `2026-10-01T09:30:00` (UTC) or seconds since 1970. Limits use this. Without it, "now" is used |
| `external_id` | no | your own id, so the same row is counted once |
| *anything else* | no | one column per parameter your rules look at, e.g. `amount_eur`, `vendor` |

```csv
tool,external_id,occurred_at,amount_eur,vendor
payments.send,pay-001,2026-10-06T21:00:00,320,Delta Supplies
payments.send,pay-002,2026-10-07T15:00:00,1250,Orion Logistics
invoices.mark_paid,inv-001,2026-10-07T23:00:00,,
```

Empty cells are left out. JSON Lines works too: `{"tool": "payments.send", "params": {"amount_eur": 320}, "occurred_at": "2026-10-06T21:00:00"}` on each line.

**Send only the fields your rules need.** Use internal codes instead of names or personal data. Nothing leaves your machine, but the report is a file you may share.

### Step 2: write (or copy) the rules

Start from [`examples/rules-finance.json`](../examples/rules-finance.json) and change the tool names, permissions and numbers. The format is explained in [`docs/RULES.md`](RULES.md). Check it:

```bash
python -m agentdryrun rules check my-rules.json
```

### Step 3: run it

```bash
python -m agentdryrun shadow --rules my-rules.json --events my-events.csv --permissions finance:pay,finance:books --out report.html
```

Pass `--permissions` with the permissions your agent **really** holds. Without it the tool assumes the agent holds every permission named in the rules, and says so.

Changing the rules and re-running takes a second. Try it: set a lower payment ceiling, run again, and see which actions flip.

### In CI: fail the build when your agent does too much

A GitHub Action runs the same dry run on every pull request and fails the build when more actions would be refused (or would need approval, or use a tool no rule covers) than you accept:

```yaml
# .github/workflows/agent-check.yml
name: agent check
on: [pull_request]
jobs:
  dry-run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ntinosgkiou-code/agentdryrun@v0.9.0
        with:
          rules: rules.json
          events: tests/agent-events.jsonl   # recorded by your tests with the Recorder, or a trace export
          max-refused: 0                     # fail if any action would be refused
          max-unmapped: 0                    # fail if the agent uses a tool no rule covers
```

It writes a table into the job summary, uploads the HTML report as an artifact and exits with code 4 when a limit is exceeded. Inputs: `rules`, `events`, `permissions`, `max-refused`, `max-pending`, `max-unmapped`, `name`, `report`, `python-version`; outputs: `total`, `would-pass`, `would-need-approval`, `would-be-refused`. The same limits work on the command line: `python -m agentdryrun shadow ... --max-refused 0` (exit code 4). The Action is tested in this repository's own CI, on Linux and Windows, including the case where it must fail ([`action-selftest.yml`](../.github/workflows/action-selftest.yml)).

---

## 3. Verify an evidence bundle

An **evidence bundle** is the zip an auditor, insurer or customer receives. The repository includes two real ones. Both were made by the gateway for the same made-up company; one was then edited.

```bash
python verify.py examples/bundle-valid.zip \
  --log-key MHY2fDusvOBeEJjZJngCGuF/NjHtLpGLcgrHgM0EhWA= \
  --witness auditor-witness=Mwi9ce86bGM/9ctAKQeNu+bVxN9AlGJec/bNcsRab88= \
  --witness insurer-witness=wh8uZprcOMB/IjMVDoLD1cVQxvYRZ8jzoXIAssy5jbg= \
  --min-witnesses 2 --require-all
```

```text
tenant           acme-demo   (profile production, admin quorum 2)
log              omnios/acme-demo   size 67
log key pinned   YES
records checked  67   (signature check: cryptography)
witnesses        auditor-witness@67, insurer-witness@67   (covers records 0..66)
witness policy   at least 2   (records 0..66 are covered)
  act-00001: payments.send by ap-agent; approvers ['alice', 'bob']; proposed > approved > approved > executed
  act-00003: payments.send by ap-agent; approvers []; denied
============================================================
RESULT: VERIFIED
```

Now the same bundle after someone changed one approval (`alice` became `mallory`) and re-zipped it:

```bash
python verify.py examples/bundle-tampered.zip --log-key ... --witness ... --min-witnesses 2 --require-all
```

```text
PROBLEM  file records.jsonl does not match manifest.json
PROBLEM  record 11: text does not hash to its leaf
PROBLEM  scope 'all' promised 67 records, 66 verified
PROBLEM  RULE: action act-00001: record 13 (action.executed) happened with 1 approval(s), the rules required 2
============================================================
RESULT: FAILED
```

Editing the manifest does not help the attacker: its hash check is only a convenience. The real checks are the Merkle inclusion proofs and the signed checkpoint.

**The keys are public** and live in [`examples/KEYS.txt`](../examples/KEYS.txt). In real use you obtain them from the log's owner **by another route** (a call, a signed contract). A bundle that vouches for its own key proves nothing, so without `--log-key` the verifier says `UNPINNED` and warns you.

Exit codes: `0` verified (warnings may exist), `2` failed, `3` unreadable or malformed. Flags: `--min-witnesses K`, `--max-age 36h`, `--require-all`, `--max-bytes N`, `--json`.

**Three rules for whoever receives a bundle.**
1. **Use your own copy of `verify.py`** (this repository), never the one inside the bundle: whoever made the bundle wrote that one.
2. **Ask for completeness with `--require-all`.** `manifest.json` is not signed, so its `scope` label proves nothing; someone can leave records out and relabel the scope. Without `--require-all` you still get an `INCOMPLETE` warning when the bundle holds fewer records than the signed checkpoint covers, but only the flag turns it into a failure.
3. **Pin the keys** (`--log-key`, `--witness`) from a source the log's operator does not control.

A hostile bundle is treated as hostile input: members that would inflate beyond `--max-bytes` (default 256 MiB) are refused before they are read, and wrong types, deep nesting or damaged files give a clean result. [`tests/test_adversarial.py`](../tests/test_adversarial.py) runs the attacks (edited, removed, repeated and reordered records, forged leaves, proofs and checkpoints, the wrong key, stripped witnesses, relabelled scope, oversize and malformed files). That shows those attacks fail. It is not an audit.

### What `verify.py` checks

1. The bundle's files match their manifest hashes (a convenience, not a security check).
2. The checkpoint is signed by the **pinned** log key.
3. Every record: its text hashes to its leaf, the leaf is in that tree (inclusion proof, RFC 9162), the text is canonical JSON, consecutive records are chained.
4. Witness cosignatures: which trusted witnesses signed which size and when, and whether the log provably extends what they saw.
5. **Completeness:** whether the bundle holds every record the signed checkpoint covers (`INCOMPLETE` warning, or a failure with `--require-all`).
6. **The rules recorded in the log were followed:** enough distinct approvers, none of them the agent, approver groups respected, no execution before approval, and every change to rules or keys had the other admins' approvals it needed.

Full format: [`docs/EVIDENCE-BUNDLE-SPEC.md`](EVIDENCE-BUNDLE-SPEC.md). Anyone can write a second verifier from that page. If it disagrees with this one on any bundle, that is a bug report ([SECURITY.md](../SECURITY.md)).

---

## 4. Run a witness

A witness is a service run by **someone other than the log's operator** (an auditor, an insurer, your internal audit). It remembers the last checkpoint it accepted and cosigns a new one only with proof that it extends the old. A log that rewrites the past cannot get a witness to sign.

```bash
pip install -r requirements.txt
python -m agentdryrun witness init --out witness --name my-witness            # prints the witness's public key
python -m agentdryrun witness serve --config witness/witness.json --port 8100  # put TLS in front
```

Give the log's owner your public key and your URL. A witness only ever says *"I saw this checkpoint and it extends the previous one"*. It does **not** say the history is correct or complete. Details, independence levels and failure modes: [`docs/WITNESS.md`](WITNESS.md).

**Independence is relative.** A witness you run yourself for a log you also run proves nothing about you.

---

