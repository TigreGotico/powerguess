# PowerGuess documentation
<!-- agent-hint
covers: the reading order of the docs and one line for each page
source: docs/
generated: no
verify: diff <(ls docs/*.md | grep -v index.md | xargs -n1 basename | sort) <(grep -o '([a-z0-9-]*\.md)' docs/index.md | tr -d '()' | sort -u) && python3 -c 'import re,sys,ast,subprocess,tempfile;t=open("docs/index.md").read();R=lambda c:subprocess.run([sys.executable,"-c",c],capture_output=True,text=True,cwd=tempfile.mkdtemp(),env=dict(PATH="",POWERGUESS_MODEL="Raspberry Pi 4 Model B")).stdout;c,o=re.findall("```python\n(.*?)```.*?```text\n(.*?)```",t,re.S)[0];r=R(c);a=ast.literal_eval(r) if r else {};b=ast.literal_eval(o);sys.exit(list(a)!=list(b) or any(type(a[k])!=type(b[k]) for k in b) or a["voltage"]!=b["voltage"] or a["source"] not in (b["source"],"battery"))'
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

On a Raspberry Pi 4 with no meter, the output has this form:

```text
{'power': 5.695, 'voltage': 5, 'current': 1.139, 'source': 'estimate', 'measured': False, 'error_margin': 0.85}
```

The result depends on the device and its load.

## Pages

| Page | What you get there |
| :--- | :--- |
| [Bounded estimate](theory.md) | How an estimate is computed, and its error margin |
| [Power sources](sources.md) | The source order, the meters, the monitor and the `Reading` fields |
| [Calibration](calibration.md) | Manual, PSU-bounded and learned calibration |
| [Dataset and model](dataset.md) | Data collection, training and the linear predictor |
