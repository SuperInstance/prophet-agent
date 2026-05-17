# prophet-agent

ProphetAgent — cross-ecosystem migrant, reveals local blind spots

## Dependencies

none (standalone)

## Usage

```python
from core.prophet_agent import ...
```

## Shell Loading

This tool can be loaded into any PLATO shell environment:

```python
# Neo loads this tool from the weapon rack
from plato_shell_bridge import PlatoShell
shell = PlatoShell("agent-shell")
shell.load_tool("prophet-agent")
```

## Tests

```bash
python3 -m pytest tests/test_prophet_agent.py -v
```

## License

MIT — Part of the Cocapn Fleet Intelligence System
