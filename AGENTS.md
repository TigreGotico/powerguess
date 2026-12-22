# PowerGuess

PowerGuess is a library that estimates or measures the power draw of a Linux device. It reports watts and the source of each value. It has no I/O bridge. The companion project linux2mqtt depends on it and does the MQTT and Home Assistant work.

Work goes to `dev`. `master` holds stable releases.

## Repository map

| Path | Content |
| :--- | :--- |
| `powerguess/reading.py` | `Reading`: value, source and error margin |
| `powerguess/guess.py` | `PowerStatMonitor`: source order, estimate, energy, bounds, callbacks |
| `powerguess/calibration.py` | `Calibration` and `AutoCalibrator` |
| `powerguess/ina219.py` | INA219 I2C meter (`ina219` extra) |
| `powerguess/pmic.py` | Raspberry Pi 5 PMIC power through `vcgencmd` |
| `powerguess/model.py` | `FEATURES`, `current_features`, `LinearPredictor` |
| `powerguess/utils.py` | Battery reads in `/sys`, model detection, CPU temperature |
| `powerguess/models/` | Device profiles: idle, avg and load values |
| `dataset.py`, `train.py` | Collect measured rows and fit a model |
| `docs/` | The documentation, see `docs/index.md` |
| `test/` | Offline test suite |

## Setup and test

```bash
uv venv
uv pip install --python .venv/bin/python --prerelease=allow -e ".[test]"
.venv/bin/pytest -q
```

## Rules

- PowerGuess reports whole-device watts only. CPU, GPU and Pi telemetry, MQTT, cost and the calibration wizard belong in linux2mqtt.
- Each `Reading` has a `source`. Each estimate has an `error_margin`.
- Give only measured readings to `AutoCalibrator` and `dataset.py`.
- Do not depend on OVOS. Use `shutil.which`, not `distutils`.
- Keep state on the `PowerStatMonitor` instance, not on the class.
- Tests run offline and mock the `/sys` reads.
- Release automation writes `powerguess/version.py`. Do not edit it.
