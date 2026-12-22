# Dataset and model
<!-- agent-hint
covers: how to collect measured data and fit a predictor
source: dataset.py, train.py, powerguess/model.py
generated: no
verify: python3 -c 'import re,sys,ast,subprocess,tempfile;f="docs/dataset.md";t=open(f).read();b=re.findall("```python\n(.*?)```(?:\n\n```text\n(.*?)```)?",t,re.S);I=lambda c:exec(compile(ast.Module([n for n in ast.parse(c).body if isinstance(n,(ast.Import,ast.ImportFrom))],[]),f,"exec"));[I(c) for c,o in b];sys.exit(not any(o for c,o in b) or any(subprocess.run([sys.executable,"-c",c],capture_output=True,text=True,cwd=tempfile.mkdtemp()).stdout!=o for c,o in b if o))'
see: calibration.md
-->

This page tells you how to collect pairs of device features and measured watts, and how to fit a linear predictor to them. `dataset.py` and `train.py` are scripts in the repository root. The installed package does not hold them.

## Train and predict

This example fits 8 made-up rows and predicts one value. Run it from the repository root.

```python
import train
from powerguess.model import LinearPredictor

rows = [{"cpu_percent": p, "watts": 2.0 + 0.04 * p} for p in range(0, 80, 10)]
model = train.fit(rows, features=["cpu_percent"])
print(model["intercept"], model["coefficients"])
predictor = LinearPredictor(model["coefficients"], model["intercept"])
print(round(predictor.predict({"cpu_percent": 50}), 2))
```

```text
2.0 {'cpu_percent': 0.04}
4.0
```

## Collect

```bash
python dataset.py --out powerguess.jsonl --samples 500 --interval 5
```

The script writes one JSON line for each measured reading. It never writes an estimate. It builds a monitor without `ina219=` and `pmic=True`, so its sources are the battery and `powerstat`. A device with neither writes nothing.

A row has these keys:

```json
{"ts": "2026-06-04T15:00:00", "arch": "aarch64", "model": "Raspberry Pi 4 Model B",
 "cpu_percent": 37.0, "cpu_freq_mhz": 1500.0, "n_cores": 4.0, "load_avg_1m": 0.6,
 "cpu_temp_c": 48.0, "has_battery": 0.0, "source": "battery", "watts": 4.12}
```

The linux2mqtt bridge also writes this format when you set `DATASET_FILE`.

## Fit

```bash
python train.py --data powerguess.jsonl --out model.json
python train.py --data powerguess.jsonl --arch aarch64 --out pi.json
```

`train.py` uses ordinary least squares in plain Python. It needs at least 7 rows. It prints the error on the training rows. Fit one model for each architecture, because x86 and ARM devices behave differently.

The features are `powerguess.model.FEATURES`: `cpu_percent`, `cpu_freq_mhz`, `n_cores`, `load_avg_1m`, `cpu_temp_c` and `has_battery`.

## Use a model

Load the file with `LinearPredictor.load("model.json")` and pass it as `PowerStatMonitor(predictor=...)`. The predictor never returns less than 0. In linux2mqtt, set `MODEL_FILE`. A richer model fits the same interface: `predict(features) -> watts`.

---
[← Calibration](calibration.md) · [Home](index.md)
