# Calibration
<!-- agent-hint
covers: how to fit the estimate to one device
source: powerguess/calibration.py
generated: no
verify: python3 -c 'import re,sys,ast,subprocess,tempfile;f="docs/calibration.md";t=open(f).read();b=re.findall("```python\n(.*?)```(?:\n\n```text\n(.*?)```)?",t,re.S);I=lambda c:exec(compile(ast.Module([n for n in ast.parse(c).body if isinstance(n,(ast.Import,ast.ImportFrom))],[]),f,"exec"));[I(c) for c,o in b];sys.exit(not any(o for c,o in b) or any(subprocess.run([sys.executable,"-c",c],capture_output=True,text=True,cwd=tempfile.mkdtemp()).stdout!=o for c,o in b if o))'
see: dataset.md
-->

The bundled profiles are coarse: a small PC and a gaming PC get the same `pc_generic` profile. A `Calibration` replaces the profile with the idle and peak watts of your device.

## Example

```python
from powerguess import Calibration

cal = Calibration(idle_power=2.7, load_power=6.4, voltage=5.0)
cal.save("calibration.json")
print(round(Calibration.load("calibration.json").benchmarks()["avg"]["power"], 2))
print(Calibration.from_psu(idle_power=2.7, psu_watts=15))
```

```text
4.55
Calibration(idle_power=2.7, load_power=15, voltage=5.0, idle_current=None, load_current=None, source='psu-bound')
```

## Steps

1. Measure the idle power with a meter.
2. Measure the peak power under load. Without a load test, use `from_psu` with the power supply rating. The margin of the estimate is then wide.
3. Pass the result to `PowerStatMonitor(calibration=cal)`.

The guided calibration tool `linux2mqtt-calibrate` is part of [linux2mqtt](https://github.com/TigreGotico/linux2mqtt).

## Environment variables

`Calibration.from_env()` reads these variables. The library does not call it by itself. It returns `None` without the idle value and a peak or PSU value.

| Variable | Meaning |
| :--- | :--- |
| `CALIBRATION_IDLE_W` | Idle watts |
| `CALIBRATION_LOAD_W` | Peak watts |
| `CALIBRATION_PSU_W` | Power supply rating, used when there is no peak value |
| `CALIBRATION_VOLTAGE` | Volts, default `5.0` |

## Learn from measured readings

`AutoCalibrator` keeps the last 500 measured values. After 10 values, it takes the 5th percentile as idle and the 95th percentile as peak. It ignores estimates. With `path=`, it saves the result each 20 readings.

```python
from powerguess import AutoCalibrator, Reading

auto = AutoCalibrator()
for watts in [3, 3, 4, 4, 5, 5, 6, 6, 7, 7]:
    auto.update(Reading(watts, 5.0, watts / 5.0, "ina219"))
cal = auto.calibration()
print(cal.idle_power, cal.load_power, cal.source)
```

```text
3 7 auto
```

Pass it as `PowerStatMonitor(auto_calibrator=auto)` and call `start()`. A `calibration=` value has priority over the learned one.

---
[← Power sources](sources.md) · [Home](index.md) · [Next →](dataset.md)
