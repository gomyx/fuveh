# fuveh

fuveh handles dkim selector for email addresses and headers with no configuration and no third-party packages.

fuveh - dkim selector for email addresses and headers, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about dkim selector
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/fuveh/releases) and [wiki](https://github.com/gomyx/fuveh/wiki)

## Motivation

Background. Plus addressing (user+tag) is supported by many providers but not all. On top of that, the local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/gomyx/fuveh
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m fuveh sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Display names with commas must be quoted.
- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters.

## Sample output

```
fuveh [pass] address #1: plus addressing (user+tag) is supported by many providers bu
fuveh [pass] address #2: the local part is case-sensitive by spec but almost never in
fuveh [repair] address #3: display names with commas must be quoted
fuveh [note] address #4: a valid syntax says nothing about whether the mailbox exists
fuveh [pass] address #5: internationalized addresses need SMTPUTF8 support end to end
fuveh [pass] address #6: header lines must be folded under 998 characters
fuveh [repair] address #7: plus addressing (user+tag) is supported by many providers bu
fuveh [repair] address #8: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
