# Agent Instructions

## Project shape

- This is a Python monitor for Modbus-compatible home inverters, with InfluxDB storage and Grafana dashboards.
- `monitor/monitor.py` is the scheduled entry point. It creates `DataStore`, reads the configured BMS and inverter, writes measurements, and applies charging control.
- `monitor/ups/` contains the shared device abstractions, BMS implementations, and inverter drivers. Keep register addresses, scaling, signed values, and serial settings aligned with the target hardware.
- `monitor/solcast.py` and `monitor/forecastsolar.py` handle solar forecasts; `dashboards/` contains Grafana dashboard JSON and `grafana-provisioning/` contains provisioning configuration.
- `references/` contains standalone Modbus/serial investigation scripts for hardware bring-up.

## Commands

- Local syntax check: `python3 -m compileall monitor`
- Build and run the deployment: `docker compose up -d --build`
- Inspect services and logs with `docker compose ps` and `docker compose logs monitor`.
- `monitor/testMonitor.py` talks to a physical inverter and needs an inverter model plus serial device, for example `python3 monitor/testMonitor.py Axioma /dev/ttyACM0`.
- `monitor/testForecast.py` requires a reachable InfluxDB forecast measurement and is interactive; do not treat it as an isolated unit-test suite.
- There is no configured pytest or lint command in this repository. Prefer a focused syntax check and hardware-free checks when changing code.

## Development constraints

- Do not run `monitor/monitor.py` or `monitor/solcast.py` casually: importing/executing them can connect to InfluxDB, access serial devices, and change inverter or charging state.
- Hardware-backed paths expect Linux device nodes such as `/dev/ttyUSB0` and `/dev/ttyACM0`, Docker privileged mode, and the environment/configuration described in [`docker-compose.yml`](docker-compose.yml).
- Keep configuration names and defaults compatible with `docker-compose.yml` and `monitor/ups/_data_.py`; document intentional changes to operational behavior.
- Keep inverter-specific behavior in the corresponding driver under `monitor/ups/` rather than adding model branches to shared abstractions unless the behavior is genuinely shared.
- Preserve measurement names, field names, tags, and register semantics because Grafana dashboards and InfluxDB queries depend on them.
- Avoid changing dashboard JSON or deployment settings as part of an unrelated Python change.
- Use ASCII for new text unless the surrounding file already requires another character set. Do not commit generated `__pycache__/` files.

## Documentation

- Start with [`Readme.md`](Readme.md) for deployment, supported inverter models, Modbus discovery, and Grafana usage.
- Check [`docker-compose.yml`](docker-compose.yml) for the supported runtime environment and configuration surface before changing startup behavior.
