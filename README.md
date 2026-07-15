# PII Redactor Skill

A self-contained, offline, **zero-dependency** FinChip Studio Skill that
detects personal data (PII) in inline text and produces a **REDACTED** copy —
for scrubbing documents before publishing.

It has one mode:

1. **redact** — scan each inline document for PII and return a redacted copy
   plus a masked findings list.

Detectors (each match becomes a `[REDACTED_<TYPE>]` token):

| Type          | What it matches                                            |
| ------------- | ---------------------------------------------------------- |
| `EMAIL`       | Standard email addresses                                   |
| `PHONE`       | Loose intl / US phone numbers (needs a separator or `+`)   |
| `CREDIT_CARD` | 13–19 digit sequences that pass the **Luhn** checksum      |
| `SSN`         | US SSN `###-##-####`                                        |
| `IP`          | IPv4 dotted quad (each octet 0–255)                        |
| `NAME`        | Best-effort: gazetteer + cues + `Name:`/`Author:`/`作者：`/`姓名：` labels + `extra_names` |

The text is always supplied **inline** (`files[].content`), so the Skill runs
completely offline: no network, no API keys, no filesystem writes.

> **NAME detection is intentionally high-recall / best-effort** — it may over-
> or under-redact. Always have a human review the redacted output. This Skill
> provides redaction assistance, **not legal advice**; verify the redaction
> before relying on it.

## Privacy & self-verification

- **Raw PII is never echoed.** Findings carry only a masked preview
  (`j***@***.com`, `4***`); the raw value is removed from the content and never
  reported in full.
- **Self-check.** After building each redacted copy the runner re-runs every
  detector on it. `redaction_verified` is `true` only when zero matches remain.

## Install

No installation and no `pip` are needed — the Skill uses only the Python
standard library (`json`, `argparse`, `re`, `sys`, `unicodedata`).

Just confirm you have Python 3.9 or newer:

```bash
python3 --version   # expect Python 3.9+
```

Then clone the repo and run `pii_redactor.py`. On EC2 (Amazon Linux) the system
`python3` is sufficient; there is nothing else to provision.

## Invocation

Pass a JSON file path, or pipe the JSON object on stdin:

```bash
python3 pii_redactor.py examples/redact.json
```

```bash
echo '{"mode":"redact","files":[{"path":"a.txt","content":"mail me foo@bar.io"}]}' | python3 pii_redactor.py
```

### Input shape

```jsonc
{
  "mode": "redact",
  "files": [
    { "path": "notes.txt", "content": "text to scrub ..." }
  ],
  "types": ["EMAIL", "PHONE", "SSN"],   // optional subset; defaults to all six
  "extra_names": ["Zephyr Quill"]        // optional additional names to redact
}
```

## Success output example

Running `python3 pii_redactor.py examples/redact.json` prints a single JSON
object on stdout and exits `0`:

```json
{
  "ok": true,
  "skill": "pii-redactor",
  "version": "0.1.0",
  "mode": "redact",
  "data": {
    "files": [
      {
        "path": "notes/customer_ticket.txt",
        "findings": [
          {"type": "EMAIL", "line": 3, "char_start": 60, "char_end": 82, "value_masked": "j***@***.com"},
          {"type": "CREDIT_CARD", "line": 5, "char_start": 150, "char_end": 169, "value_masked": "4***"}
        ],
        "redacted_content": "... Reach me at [REDACTED_EMAIL] ... Card on file [REDACTED_CREDIT_CARD] ...",
        "redaction_verified": true
      }
    ],
    "summary": {"files": 1, "total_findings": 10, "by_type": {"EMAIL": 1, "PHONE": 2, "CREDIT_CARD": 1, "SSN": 1, "IP": 1, "NAME": 4}},
    "redaction_verified": true
  }
}
```

Each finding is `{type, line, char_start, char_end, value_masked}`;
`char_start`/`char_end` are absolute character offsets into the NFC-normalized
content.

## Error handling

The whole program is wrapped so a Python traceback is never printed. On any
failure the Skill prints a structured envelope and exits `1`:

```json
{
  "ok": false,
  "skill": "pii-redactor",
  "version": "0.1.0",
  "error": {"code": "UNKNOWN_MODE", "message": "Unknown mode 'nope'. Expected one of: redact."}
}
```

Error codes:

- `BAD_INPUT` — input is not valid JSON, is missing `mode`/`files`, or supplies a
  malformed `files` / `types` / `extra_names` value.
- `UNKNOWN_MODE` — `mode` is not `redact`.
- `INTERNAL` — any unexpected failure (still returned as a clean envelope).

Success is `ok:true` + exit `0`; every error is `ok:false` + exit `1`.

## GitHub repo naming suggestion

`finchip-pii-redactor-skill`
