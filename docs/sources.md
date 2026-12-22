# Power sources
<!-- agent-hint
covers: which source a reading comes from and which options the monitor has
source: powerguess/guess.py, powerguess/reading.py, powerguess/ina219.py, powerguess/pmic.py
generated: no
verify: python3 -c "import re,subprocess,sys;p=re.findall(r'\x60{3}python\n(.*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/sources.md').read(),re.S);sys.exit(not p or any(subprocess.run([sys.executable,'-c',c],capture_output=True,text=True).stdout!=o for c,o in p))"
see: calibration.md
-->

This page tells you where a reading comes from and how to control the monitor.

## Read a meter

`PowerStatMonitor` accepts an INA219 object. This example uses a stand-in object with the same `read()` method, which returns volts, amps and watts:

```python
import os
os.environ["POWERGUESS_MODEL"] = "Raspberry Pi 4 Model B"

from powerguess import PowerStatMonitor

class Meter:
    def read(self):
        return 5.0, 0.8, 4.0

print(PowerStatMonitor(ina219=Meter(), use_powerstat=False).measure().as_dict())
```

```text
{'power': 4.0, 'voltage': 5.0, 'current': 0.8, 'source': 'ina219', 'measured': True, 'error_margin': 0.0}
```

With the hardware, install the `ina219` extra and pass `INA219(bus=1, address=0x40)` from `powerguess.ina219`.

## Source order

`measure()` takes the first source that gives a value.

| Order | Source | When it is used | `source` |
| :--- | :--- | :--- | :--- |
| 1 | INA219 on I2C | you pass `ina219=` | `ina219` |
| 2 | Raspberry Pi 5 PMIC, through `vcgencmd` | you pass `pmic=True` | `pmic` |
| 3 | Battery rails in `/sys/class/power_supply` | a battery discharges | `battery` |
| 4 | `powerstat` | the program is installed, and `use_powerstat` and `prefer_battery` allow it | `powerstat` |
| 5 | CPU load estimate | all other cases | `estimate` |

The PMIC source is off by default. `pmic.pmic_available()` tells you whether the device gives PMIC values. The PMIC reports no single voltage or current, so both are 0 in a `pmic` reading. In `powerstat` and `estimate` readings, a charging battery adds its charge power.

## Run in the background

`PowerStatMonitor` is a daemon thread. Add a callback, then call `start()`. The thread takes a reading each `time_between_measures` seconds. Call `stop()` to end it.

```python
import time
from powerguess import PowerStatMonitor

monitor = PowerStatMonitor(time_between_measures=1, energy_file="energy.json")
monitor.add_callback(lambda r: print(r.source, round(r.power, 2)))
monitor.start()
time.sleep(3)
monitor.stop()
print(monitor.energy_wh)
```

The output depends on the device. Only the thread adds energy and feeds an auto-calibrator. A direct `measure()` call does neither. The thread saves `energy_file` each 12 readings and at `stop()`.

## Monitor options

| Option | Default | Effect |
| :--- | :--- | :--- |
| `smooth` | `False` | Averages `powerstat` samples over 3 values |
| `time_between_measures` | `5` | Seconds between readings in the thread |
| `calibration` | `None` | A `Calibration` for the estimate |
| `auto_calibrator` | `None` | An `AutoCalibrator` |
| `ina219` | `None` | An object with `read()` |
| `pmic` | `False` | Reads the Pi 5 PMIC |
| `predictor` | `None` | A `LinearPredictor` for the estimate |
| `prefer_battery` | `False` | Skips `powerstat` |
| `use_powerstat` | `True` | Allows `sudo powerstat` |
| `energy_file` | `None` | JSON file that keeps the energy total |

## Reading fields

`Reading` has `power` (W), `voltage` (V), `current` (A), `source` and `error_margin` (W). `measured` is true for `ina219`, `pmic`, `battery` and `powerstat`. A measured reading has an error margin of 0.

---
[← Bounded estimate](theory.md) · [Home](index.md) · [Next →](calibration.md)
