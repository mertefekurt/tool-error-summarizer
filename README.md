# tool-error-summarizer

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check tool-error-summarizer`. This repository is archived.

Summarize automation tool error logs into retry, auth, timeout, and schema findings.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `auth-denied` | high | Authorization failure detected | Check scopes, credentials, and tenant access |
| `timeout` | medium | Timeout failure detected | Review retries, latency budget, and upstream health |
| `schema-mismatch` | low | Schema validation failure detected | Update tool schema or argument generation |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/tool-error-summarizer.git
cd tool-error-summarizer
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
tool fetch failed timeout retry exhausted auth denied schema mismatch
```

```bash
tool-error-summarizer examples/sample.txt
```

```text
# tool-error-summarizer report

- risk level: **high**
- score: `9`
- records scanned: `1`

## Findings

- **high** `auth-denied` in `line:1`: authorization failure detected
  - next: Check scopes, credentials, and tenant access.
- **medium** `timeout` in `line:1`: timeout failure detected
  - next: Review retries, latency budget, and upstream health.
- **low** `schema-mismatch` in `line:1`: schema validation failure detected
  - next: Update tool schema or argument generation.
```

A record that passes every check looks like this:

```text
tool fetch success duration 120ms status ok
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/tool_error_summarizer/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
