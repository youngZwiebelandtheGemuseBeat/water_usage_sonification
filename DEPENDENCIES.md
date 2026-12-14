# Dependencies

## Standalone sonification starter

- **Pure Data Vanilla** is the only software dependency. The starter uses standard Pd GUI objects, control-rate arithmetic, timing objects and built-in audio objects (`line~`, `osc~`, `*~`, `dac~`). No Deken packages or local abstractions are needed.
- **Pure Data Vanilla 0.57-0** is the reference version recorded in the existing project documentation. The earlier detector's patch load was reported as checked on native ARM64 macOS. The latest starter revision has been inspected as Pd source, but its runtime, GUI and audio behavior have not been independently tested in this update.
- **Audio output** on channels 1 and 2 is required to hear the test tone. The counter can run without DSP. A microphone, Bela board, position sensor, samples and datasets are not required.
- The counter uses a 20 ms control-rate interval. The pitch ramp also uses 20 ms and does not assume a specific audio sample rate.

Download Pd from [Miller Puckette’s software page](https://msp.ucsd.edu/software.html). On Apple Silicon, use the native ARM64 slice of the macOS build. No Rosetta or internet connection is required to run the installed starter.

## Earlier microphone-based detector

The following dependencies apply only to the earlier `Wasserhahn.pd` prototype as described in the existing documentation. They are not required by the starter patch.

- **`sigmund~`** ships with Pd Vanilla. The detector uses its `quality` outlet. No additional Deken package is required for it.
- **Microphone input** on channel 1 is required for live detection. The detector reads the configured sample rate at DSP startup and uses a local 2,048-sample block with 4× overlap for the FFT. Audio device and sample rate are set in Pd’s audio settings.
- The detector loads its modules through `[declare -path abstractions]`, relative to `Wasserhahn.pd`. It runs offline and needs no samples or datasets.

## Planned Bela integration

Bela and a suitable position sensor are future hardware dependencies. The exact board, sensor, electrical interface, calibration and Pd channel mapping are not yet specified or tested. Document those once selected. They are not requirements for the current desktop starter.

If a future change requires a third-party external, record its name, version, architecture and purpose here. In Pd, use **Help → Find Externals** to find the matching package. On an Apple Silicon Mac, look for macOS ARM64 or universal builds.
