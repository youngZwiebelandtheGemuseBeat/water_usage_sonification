# Changelog

## [Unreleased]

### Added

- Standalone Pd Vanilla starter for simulating a water tap with a 0–6 l/min slider, without Bela or a microphone.
- Accumulated water volume in litres, with a Start toggle and manual reset.
- Placeholder sine tone with pitch based on the accumulated volume and amplitude based on the current flow rate. Closing the tap silences the tone while retaining the counter.
- Beginner-oriented setup instructions, object reference, signal flow and functional checklist for the starter.

### Changed

- Increased the counter update rate from once per second to once every 20 ms. Adjusted the volume conversion from `/ 60` to `/ 3000` to preserve the estimated flow rate.
- Added `pack f 20` and `line~` to interpolate successive frequency values for a smooth pitch rise.
- Distinguished the standalone sonification starter from the earlier microphone-based tap detector in the project documentation.

### Earlier work (retained from existing documentation)

- Live microphone-based tap detection with adjustable thresholds and EQ, a spectrum display, and a tap state indicator.
- A standalone signal-flow diagram, setup and calibration instructions, and Pd dependency and development notes.
- Git ignore and line-ending rules for Pd source files, audio assets, and local recordings and exports.

### Pending

- Rename the counter label from `Liter_gesamt` to `counter_water` in the patch.
- Integrate Bela and a calibrated position sensor, then develop the final sound design.
- Implement automatic daily reset and persistent consumption storage if required.
