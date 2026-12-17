# marid-tree-count

Need tree count for Git repositories without pulling in a framework? marid-tree-count does that one job in plain Python.

marid-tree-count: compact git utility for tree count (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about tree count
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/marid-tree-count/releases) and [wiki](https://github.com/fehoz/marid-tree-count/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/marid-tree-count
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m marid-tree-count input.git
```

Or from code:

```python
from main import run

status = run(["--report", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N refs |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, tags can be lightweight or annotated, with different metadata. Second, default branch names vary between main, master and others.

## Edge cases it handles

- Commit dates and author dates differ after a rebase.
- Branch names can contain slashes, which look like paths.
- Shallow clones hide history that age checks depend on.

## FAQ

**What about very large inputs?**
It streams refs where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Tags can be lightweight or annotated, with different metadata. Default branch names vary between main, master and others. Commit dates and author dates differ after a rebase. Branch names can contain slashes, which look like paths. Shallow clones hide history that age checks depend on. Merged branches are not always deleted on the remote.

## Example report

```
marid-tree-count: ref 1: warn - tags can be lightweight or annotated, with different metadat
marid-tree-count: ref 2: ok - default branch names vary between main, master and others
marid-tree-count: ref 3: warn - commit dates and author dates differ after a rebase
marid-tree-count: ref 4: ok - branch names can contain slashes, which look like paths
marid-tree-count: ref 5: warn - shallow clones hide history that age checks depend on
marid-tree-count: ref 6: warn - merged branches are not always deleted on the remote
marid-tree-count: ref 7: warn - tags can be lightweight or annotated, with different metadat
marid-tree-count: ref 8: ok - default branch names vary between main, master and others
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
