# PowerGuess documentation
<!-- agent-hint
covers: the reading order of the docs and one line for each page
source: docs/
generated: no
verify: diff <(ls docs/*.md | grep -v index.md | xargs -n1 basename | sort) <(grep -o '([a-z0-9-]*\.md)' docs/index.md | tr -d '()' | sort -u)
see: ../README.md
-->

PowerGuess gives the power draw of a Linux device in watts, and names the source of each value.

```mermaid
flowchart LR
    A[INA219] -->|no value| B[Pi PMIC] -->|no value| C[Battery discharge] -->|no value| D[powerstat] -->|no value| E[Estimate]
```

## Quickstart

```bash
uv pip install --prerelease=allow powerguess
```

```python
from powerguess import PowerStatMonitor

print(PowerStatMonitor().measure().as_dict())
```

The result depends on the device and its load.

## Pages

| Page | What you get there |
| :--- | :--- |
| [Bounded estimate](theory.md) | How an estimate is computed, and its error margin |
| [Power sources](sources.md) | The source order, the meters, the monitor and the `Reading` fields |
| [Calibration](calibration.md) | Manual, PSU-bounded and learned calibration |
| [Dataset and model](dataset.md) | Data collection, training and the linear predictor |
