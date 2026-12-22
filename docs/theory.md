# The bounded estimate
<!-- agent-hint
covers: how PowerGuess computes an estimate and its error margin
source: powerguess/guess.py:PowerStatMonitor.estimate, powerguess/guess.py:PowerStatMonitor.estimate_error
generated: no
verify: python3 -c 'import re,sys,ast,subprocess,tempfile;f="docs/theory.md";t=open(f).read();b=re.findall("```python\n(.*?)```(?:\n\n```text\n(.*?)```)?",t,re.S);I=lambda c:exec(compile(ast.Module([n for n in ast.parse(c).body if isinstance(n,(ast.Import,ast.ImportFrom))],[]),f,"exec"));[I(c) for c,o in b];sys.exit(not any(o for c,o in b) or any(subprocess.run([sys.executable,"-c",c],capture_output=True,text=True,cwd=tempfile.mkdtemp()).stdout!=o for c,o in b if o))'
see: sources.md
-->

This page tells you how PowerGuess computes a value when no meter gives one.

## The envelope

A powered device draws at least its idle power. It cannot draw more than its power supply delivers over a sustained period. Thus the draw stays between two values:

```
idle_W  <=  draw(t)  <=  peak_W
```

The same two values bound the energy over a time `T`, without load data: at least `idle_W x T`, and at most `peak_W x T`. A power supply rating is a safe but loose peak. A measured peak is tighter.

## The curve

A device profile holds three points: `idle`, `avg` and `load`. PowerGuess maps the CPU load onto two straight segments:

- From 0 to 60 percent load, the estimate goes from `idle` to `avg`.
- From 60 to 100 percent load, the estimate goes from `avg` to `load`.

The error margin is the larger of 20 percent of `load - idle` and 15 percent of the estimate.

```python
import os
os.environ["POWERGUESS_MODEL"] = "Raspberry Pi 4 Model B"

from powerguess import PowerStatMonitor

monitor = PowerStatMonitor(use_powerstat=False)
print(monitor.bounds())
print(monitor.benchmarks["avg"]["power"])
print(monitor.estimate_error(5.1))
```

```text
(2.7, 6.4)
5.1
0.76
```

When you give a predictor, its value replaces the curve (see [Dataset and model](dataset.md)). If the battery charges, the estimate adds the charge power.

## Profiles

The package holds profiles in `powerguess/models/`. PowerGuess selects one from the model string:

| Model string or machine | Profile |
| :--- | :--- |
| contains `Raspberry Pi 4` | `pi4.json` |
| contains `Raspberry Pi 3 Model B Plus` | `pi3bplus.json` |
| contains `Raspberry Pi 3` | `pi3b.json` |
| contains `Raspberry Pi 2` | `pi2b.json` |
| contains `Raspberry Pi Zero` | `pi0.json` |
| contains `U500-H` | `minipc_generic.json` |
| `x86_64` with a battery | `laptop_generic.json` |
| `aarch64`, or another Raspberry Pi | `sbc_generic.json` |
| all others | `pc_generic.json` |

The model string comes from `POWERGUESS_MODEL`, then the device tree, then `sudo -n dmidecode`.

---
[Home](index.md) · [Next →](sources.md)
