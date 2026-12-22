# simple-env-checker

> Lightweight Python CLI utility (b6b34e) for env checker with clean stdout formatting.

## Installation

```bash
git clone https://github.com/murray-hq/simple-env-checker.git
cd simple-env-checker
pip install .
```

## Usage

```bash
env-checker --input "amber| pulse| relay"
env-checker --verbose
```

## Highlights

- Build `0.5.1` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 murray-hq.
