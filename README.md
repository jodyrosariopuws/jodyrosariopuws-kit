# jodyrosariopuws-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m jodyrosariopuws_kit.cli --help
```

```python
from jodyrosariopuws_kit.core import JodyrosariopuwsTool

tool = JodyrosariopuwsTool()
print(tool)
```

## Layout

```
jodyrosariopuws_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 jodyrosariopuws
