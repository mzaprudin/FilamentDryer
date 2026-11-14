<p align="center"><strong>English</strong> · <a href="README.RU.md">Русский</a></p>

<h1><img src="assets/readme/hero-en.svg" width="100%" alt="Filament Dryer — drying and storage for two spools"></h1>

ESP32 firmware for **drying and storing two filament spools**. It estimates
moisture release from chamber air, controls heat and ventilation, then switches
to storage when the preset's drying criterion or time limit is reached.

The device works from an OLED screen and rotary encoder without Wi-Fi. A web
panel provides control, telemetry, weight calibration and firmware updates.
Firmware version: **0.2.2**.

**Status: Breadboard prototype tested, PCB routed (ready for fabrication)**

[![CI](https://github.com/mzaprudin/FilamentDryer/actions/workflows/ci.yml/badge.svg)](https://github.com/mzaprudin/FilamentDryer/actions/workflows/ci.yml)

[PCB](#pcb) · [Engineering decisions](#engineering-decisions) · [Build and run](#build-and-run)

## PCB

3D model of the board and its top and bottom layouts.

<p align="center">
  <a href="docs/assets/pcb-3d.png"><img src="docs/assets/pcb-3d.png" width="700" alt="FilamentDryer PCB 3D model"></a>
</p>

<p align="center">
  <a href="docs/assets/pcb-top.svg"><img src="docs/assets/pcb-top.svg" width="400" alt="PCB top layout"></a>
  <a href="docs/assets/pcb-bottom.svg"><img src="docs/assets/pcb-bottom.svg" width="400" alt="PCB bottom layout"></a>
</p>

## Engineering decisions

- **Estimate moisture release.** The change in absolute humidity — water vapour
  per volume of air — provides a drying signal in the closed chamber at a stable
  temperature. Short ventilation pulses exchange the air between measurements.
- **Dry, store and re-dry.** Two quiet measurement windows and the preset's minimum
  time permit `Hold`, the storage phase. Windows also end by time, without an extra
  purge. In storage, a quiet window followed by a new wet window permits re-drying.
- **Control air and heater separately.** An air-temperature PID sets the heater's
  target temperature. An inner thermostat switches the heater on and off around
  that target, with a ceiling below its configured limit.
- **Apply fan commands first.** The actuator layer raises fan duty to its minimum
  whenever heating is requested, then applies the heater command. Temperature
  checks and a separate thermal fuse are also part of the design.

Hardware: ESP32-WROOM-32D, AHT30 air sensor, heater NTC thermistor, two HX711 load
cells, a 24 V PTC heater, fans and a servo vent. Weight readings support spool
monitoring; the moisture estimate uses the air sensor.

## Build and run

With PlatformIO Core 6.2.0 installed, from the repository root:

```sh
pio test -e native
pio run -e esp32dev
pio run -e esp32dev -t upload
pio run -e esp32dev -t uploadfs
```

Pinned development tools are listed in [requirements-dev.txt](requirements-dev.txt).
The last command installs the web panel. Wi-Fi setup opens from `WIFI SETUP →
Start` on the device; the screen shows the hotspot password. After setup, the
panel is available at `http://dryer.local`.

The 37 native tests cover the fan interlock, temperature cascade, ventilation
cycle, humidity regression and drying-state transitions. CI also runs 14 Python
telemetry tests and builds both firmware profiles and LittleFS. Reports and
firmware images are available as workflow artifacts.

[Architecture](docs/ARCHITECTURE.md) contains wiring, control details, API and OTA
instructions. [Measurements](docs/MEASUREMENTS.md) explains how to capture a real
cycle and plot temperatures, humidity, ventilation and the transition to `Hold`.
The initial dryness thresholds are parameters for calibration on real spools.

[MIT license](LICENSE).
