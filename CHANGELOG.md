# Changelog

## [Unreleased]

### Added

- Standalone Pd Vanilla starter patch: `counter_water_1.pd`.
- Slider-based tap simulation with an assumed flow rate of 0–6 litres per minute.
- Cumulative water counter updated every 20 ms, with a start/stop toggle and manual reset.
- Sine-tone sonification with a base frequency of 220 Hz and a pitch increase of 100 Hz per litre.
- Smooth pitch transitions using 20 ms signal-rate ramps.
- Amplitude controlled by the current flow rate, with silence when the tap is closed.
- Project setup instructions, object reference, signal-flow diagram and functional checklist.
