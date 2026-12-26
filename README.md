<p align="center"><img src="assets/cyber-legends-official-logo.png" alt="Cyber Legends official logo" width="260"></p>

# Consent Record Validator

Validate consent capture, withdrawal and proof records.

Part of the Cyber Legends GitHub expansion (compliance). Offline, Python 3.10+,
standard library only. No network calls, no telemetry, no data leaves your machine.

![Workflow](assets/workflow.svg)

## Quick start

```bash
python3 src/consent_record_validator.py --input examples/sample.json
python3 src/consent_record_validator.py --input examples/failing.json --fail-under 90
python3 -m unittest discover -s tests -v
```

## Checks

| Field | Expected | Severity | Finding |
|---|---|---|---|
| `timestamp_recorded` | == `True` | high | Consent timestamp missing |
| `purpose_recorded` | == `True` | critical | Consent purpose missing |
| `withdrawal_available` | == `True` | critical | Withdrawal not available |
| `granular` | == `True` | medium | Consent not granular |
| `version_recorded` | == `True` | medium | Notice version not recorded |

## Output

JSON with `score` (0-100), `grade` (`pass` >= 90, `review` >= 70, else `fail`),
`checks`, `passed`, and `findings` (field, severity, message, expected, actual).
Missing fields fail their check rather than being silently skipped.

## Examples

- `examples/sample.json` - passing evidence
- `examples/failing.json` - one control missing, for CI gate testing

## Limitations

This tool checks the evidence values you supply; it does not collect evidence
from live systems and is not legal, audit or compliance advice. Verify findings
against your own policies and qualified reviewers before acting.

## License and security

MIT - see [LICENSE](LICENSE). Vulnerability reporting: [SECURITY.md](SECURITY.md).

Cyber Legends, Lahore - https://cyberlegends.org - info@cyberlegends.org
Imagin The Possibility
