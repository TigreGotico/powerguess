# PowerGuess
<!-- agent-hint
covers: what PowerGuess does and how to start
source: powerguess/guess.py, powerguess/calibration.py, pyproject.toml
generated: no
verify: python3 -c 'import re,sys,ast,subprocess,tempfile;f="README.md";t=open(f).read();b=re.findall("```python\n(.*?)```(?:\n\n```text\n(.*?)```)?",t,re.S);I=lambda c:exec(compile(ast.Module([n for n in ast.parse(c).body if isinstance(n,(ast.Import,ast.ImportFrom))],[]),f,"exec"));[I(c) for c,o in b];sys.exit(not any(o for c,o in b) or any(subprocess.run([sys.executable,"-c",c],capture_output=True,text=True,cwd=tempfile.mkdtemp()).stdout!=o for c,o in b if o))'
see: docs/index.md
-->

PowerGuess measures or estimates the power draw of a Linux device, in watts. Each reading names its source, so you can tell a measurement from an estimate. It is a library only. The companion project [linux2mqtt](https://github.com/TigreGotico/linux2mqtt) publishes the readings to Home Assistant over MQTT.

## Install

```bash
uv pip install --prerelease=allow powerguess              # core
uv pip install --prerelease=allow "powerguess[ina219]"    # with INA219 power monitor support
```

## Quickstart

This example reads the envelope of a Raspberry Pi 4 profile, then the envelope of a calibrated device.

```python
import os
os.environ["POWERGUESS_MODEL"] = "Raspberry Pi 4 Model B"  # select the device profile

from powerguess import Calibration, PowerStatMonitor

print(PowerStatMonitor(use_powerstat=False).bounds())
cal = Calibration(idle_power=2.2, load_power=7.0)
print(PowerStatMonitor(calibration=cal, use_powerstat=False).bounds())
```

```text
(2.7, 6.4)
(2.2, 7.0)
```

To take a reading, call `measure()`:

```python
from powerguess import PowerStatMonitor

reading = PowerStatMonitor().measure()
print(reading.as_dict())
```

The result depends on the device and its load. Without a model override or a device tree, PowerGuess runs `sudo -n dmidecode` to find the model. When `powerstat` is installed, `measure()` runs `sudo powerstat`. Use `use_powerstat=False` to stop that.

## Documentation

| Page | What you get there |
| :--- | :--- |
| [Index](docs/index.md) | The reading order |
| [Bounded estimate](docs/theory.md) | How an estimate is computed |
| [Power sources](docs/sources.md) | Which meter is used, and the monitor options |
| [Calibration](docs/calibration.md) | How to fit the estimate to your device |
| [Dataset and model](docs/dataset.md) | How to collect data and train a predictor |

## License

Apache-2.0. See [LICENSE](LICENSE).
